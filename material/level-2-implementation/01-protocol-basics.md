# Level 2 · 01 — 프로토콜 기본기 / Protocol Basics

> **이 문서에서 다루는 것**
> 메시지 내부(필드)를 보기 전에, OpenRTB가 **어떻게 실려 오가는지** — 전송 방식, 콘텐츠 타입,
> 버전 헤더, 무입찰(no-bid) 처리, 제한시간(`tmax`), 압축, 통화·보안 같은 "배관(plumbing)"을 정리합니다.
> **선수 지식**: Level 1 전체.

---

## 1. 한 줄 그림 / The wire in one line

> **거래소(Exchange)가 입찰자(Bidder)의 엔드포인트로 `BidRequest`(JSON)를 HTTP POST 하면,
> 입찰자는 HTTP 응답 본문으로 `BidResponse`(JSON)를 돌려준다.**

OpenRTB는 새 네트워크 프로토콜을 만들지 않습니다. **평범한 HTTP 위에 JSON을 얹은 것**이 전부입니다.
그래서 어떤 언어/프레임워크로도 구현할 수 있습니다.

```mermaid
sequenceDiagram
    participant EX as Exchange
    participant BD as Bidder (DSP)
    EX->>BD: POST /bid  (Content-Type: application/json)<br/>body = BidRequest JSON
    alt 입찰함 / Bid
        BD-->>EX: 200 OK<br/>body = BidResponse JSON
    else 입찰 안 함 / No bid
        BD-->>EX: 204 No Content (본문 없음)
    end
```

---

## 2. 전송 / Transport

| 항목 | 규약 |
|---|---|
| 메서드 | **HTTP POST** (BidRequest를 본문에 실음) |
| 요청 본문 | `BidRequest` 직렬화 결과 (기본 **JSON**) |
| 응답 본문 | `BidResponse` 직렬화 결과 (입찰 시) |
| `Content-Type` | `application/json` (JSON일 때) |
| 보안 | **HTTPS/TLS 권장.** OpenRTB 3.0은 **TLS 1.2+ 필수** |

> **직렬화 포맷**: 기본은 JSON. OpenRTB 3.0은 계층 분리 덕에 ProtoBuf/Avro 같은 바이너리 포맷도
> `Content-Type`으로 협상해 쓸 수 있게 했지만, 실무 2.x에서는 사실상 JSON입니다.

---

## 3. 버전 헤더 / Version header

거래소와 입찰자가 서로 어떤 OpenRTB 버전으로 말하는지 HTTP 헤더로 알립니다.

```http
POST /bid HTTP/1.1
Content-Type: application/json
x-openrtb-version: 2.6
```

- 권장 헤더명은 **`x-openrtb-version`**.
- 양쪽이 합의한 버전이 맞아야 필드 해석이 어긋나지 않습니다.

---

## 4. 무입찰 처리 / No-bid handling ⚠️

입찰하지 않을 때 어떻게 응답하느냐는 **성능에 직결**됩니다. 초당 수십만 건 중 대부분이 무입찰이기 때문입니다.

| 방법 | 설명 | 권장도 |
|---|---|---|
| **HTTP 204 No Content** | 본문 없는 204 응답. 파싱 비용 0 | ✅ 가장 권장 (대량 무입찰에 효율적) |
| **빈 BidResponse + `nbr`** | 200 + `{"id":"...","nbr":2}` 형태로 **무입찰 사유** 전달 | 진단·분석이 필요할 때 |

- `nbr`(No-Bid Reason) 코드 예: `1` = Technical Error, `2` = Invalid Request, `8` = Unmatched User 등.
  전체 코드는 [Level 3-06 엣지케이스](../level-3-advanced/06-edge-cases.md)에서 정리합니다.
- ⚠️ **혼동 주의**: 빈 `seatbid`가 없는 응답(무입찰)과, "졌다"는 패찰(`lurl`)은 다른 개념입니다.
  무입찰은 "애초에 안 샀다", 패찰은 "샀는데 경매에서 졌다".

---

## 5. 제한시간 / Timeout (`tmax`)

`BidRequest.tmax`는 거래소가 "이 밀리초(ms) 안에 응답이 안 오면 무시하겠다"는 **응답 마감시간**입니다.

```json
{ "id": "abc-123", "tmax": 120, "imp": [ ... ] }
```

- 입찰자는 자신의 네트워크 왕복(RTT)을 감안해 **실제 연산 예산은 `tmax`보다 짧게** 잡아야 합니다.
- 거래소는 마감을 넘긴 응답을 **타임아웃 처리(폐기)** 합니다. 늦은 정답보다 제때의 무입찰이 낫습니다.
- 그래서 OpenRTB 입찰 시스템 설계의 핵심은 항상 **저지연(low latency)** 입니다.

---

## 6. 압축 / Compression

요청·응답 본문은 크기가 커서(특히 데이터 세그먼트가 많을 때) 보통 gzip으로 압축합니다.

```http
Content-Encoding: gzip       # 보내는 본문이 gzip 압축됨
Accept-Encoding: gzip        # 압축된 응답을 받을 수 있음
```

- 대역폭과 전송 지연을 줄이지만 CPU 비용이 생기므로, 처리량과 트레이드오프를 봅니다.

---

## 7. 통화 / Currency (`cur`)

가격은 통화가 명시돼야 의미가 있습니다.

- `BidRequest.cur` — 거래소가 **받아줄 통화 목록**(배열). 예: `["USD","KRW"]`.
- 생략 시 **기본은 `"USD"`** 로 간주합니다.
- `BidResponse.cur` — 입찰가(`bid.price`)가 어떤 통화인지. 요청의 `cur` 중 하나여야 합니다.
- ⚠️ 가격 단위는 **CPM(1,000회 노출당 가격)**. `bidfloor`도 `price`도 모두 CPM 기준입니다.

---

## 8. 보안 플래그 / Secure (`imp.secure`)

HTTPS 페이지에 HTTP 소재를 넣으면 혼합 콘텐츠(mixed content) 차단으로 광고가 깨집니다.
그래서 임프레션 단위로 보안 요구를 알립니다.

- `imp.secure` — `1`이면 **HTTPS 소재(마크업·트래킹) 필수**, `0`이면 비보안 허용.
  명시가 없으면 비보안일 수 있으니, 모바일/웹 대부분은 `1`로 옵니다.

---

## 9. 엔드포인트와 운영 / Endpoint & ops

- 입찰자는 거래소에 **자신의 입찰 엔드포인트 URL**을 등록합니다(예: `https://bidder.example/rtb`).
- 거래소는 그 URL로 `BidRequest`를 POST하고, 같은 HTTP 응답으로 `BidResponse`를 받습니다.
- 연동 시 거래소-입찰자는 보통 **사전 합의 사항**을 맞춥니다:
  지원 버전, 지원 미디어 타입, 통화, `ext` 확장 필드, 가격 암호화 키, 쿠키 싱크 방식 등.

---

## 10. 체크리스트 / Mental checklist

OpenRTB 한 건이 오갈 때 머릿속으로 점검할 것:

1. **POST + JSON + `x-openrtb-version`** 으로 왔는가
2. `tmax` 안에 응답할 수 있는가 (못 하면 무입찰)
3. 살 거면 → `BidResponse`, 안 살 거면 → **204** (또는 `nbr`)
4. 가격은 **CPM**, 통화는 `cur` 범위 안인가
5. `imp.secure=1`이면 모든 소재·트래킹이 **HTTPS** 인가

---

## 11. 다음으로 / Next

배관을 알았으니 이제 요청 메시지의 내부 구조를 엽니다.
→ **[02 — BidRequest 해부](02-bidrequest-anatomy.md)**
