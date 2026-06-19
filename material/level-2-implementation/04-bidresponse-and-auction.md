# Level 2 · 04 — BidResponse와 경매 처리 / BidResponse & Auction Handling

> **이 문서에서 다루는 것**
> 입찰 응답(`BidResponse → SeatBid → Bid`)의 구조, 경매 타입(`at`), 그리고 낙찰·과금·패찰 통지
> (`nurl`/`burl`/`lurl`)와 치환 매크로. 가격 전략의 *깊은* 이야기는 [L3-01](../level-3-advanced/01-auction-pricing-deep.md)에서 이어집니다.
> **선수 지식**: [02-BidRequest 해부](02-bidrequest-anatomy.md), [03-광고 포맷](03-impression-formats.md).

---

## 1. 응답 객체 트리 / Response tree

```mermaid
graph TD
    RES[BidResponse] --> SB["seatbid[] (좌석별 묶음)"]
    SB --> BID["bid[] (개별 입찰)"]
    BID --> ADM[adm: 광고 소재]
    BID --> NOTE["nurl / burl / lurl"]
    RES --> NBR[nbr: 무입찰 사유]
```

- **`seatbid`** = "어느 **좌석(seat, 보통 구매자/광고주 계정)**이 낸 입찰 묶음"
- **`bid`** = 그 좌석이 특정 임프레션에 대해 부른 개별 입찰

> 한 입찰자가 여러 좌석을 대신해, 여러 임프레션에 대해, 각각 여러 후보를 낼 수 있어서 2단 배열입니다.

---

## 2. BidResponse 최상위 / Top-level

| 필드 | 타입 | 필수 | 설명 |
|---|---|---|---|
| `id` | string | **required** | 대응하는 `BidRequest.id` 그대로 반향 |
| `seatbid` | object[] | * | 입찰 묶음 배열. 입찰할 때 필수 |
| `bidid` | string | optional | 입찰자 측 응답 추적 ID. `${AUCTION_BID_ID}` |
| `cur` | string | optional | 입찰가 통화. 기본 `"USD"` |
| `nbr` | int | optional | **무입찰 사유**(No-Bid Reason). `seatbid` 없이 이것만 보낼 수 있음 |
| `ext` | object | optional | 확장 |

> 무입찰이면 `seatbid`를 비우고 `nbr`만 주거나, 아예 **HTTP 204**로 응답합니다([01-프로토콜](01-protocol-basics.md) §4).

---

## 3. SeatBid

| 필드 | 타입 | 필수 | 설명 |
|---|---|---|---|
| `bid` | object[] | **required** | 이 좌석의 입찰들 |
| `seat` | string | optional | 좌석 ID(구매자/광고주). `wseat`/`bseat` 필터와 매칭 |
| `group` | int | optional | `1`이면 묶음 내 입찰을 **전부 함께** 낙찰해야 함(all-or-nothing) |

---

## 4. Bid — 개별 입찰

응답의 알맹이. 입찰자가 "무엇을, 얼마에, 어떻게 띄울지"를 모두 담습니다.

| 필드 | 타입 | 필수 | 설명 |
|---|---|---|---|
| `id` | string | **required** | 입찰자 측 입찰 ID |
| `impid` | string | **required** | 대상 임프레션(`imp.id`)과 매칭 |
| `price` | float | **required** | 입찰가(**CPM**) |
| `adm` | string | optional | **광고 소재 마크업**(HTML/VAST XML/Native JSON). 없으면 `nurl`로 받아옴 |
| `nurl` | string | optional | **낙찰 통지 URL**(win notice). [§6](#6-통지-nurl--burl--lurl) |
| `burl` | string | optional | **과금 통지 URL**(billing notice) |
| `lurl` | string | optional | **패찰 통지 URL**(loss notice) |
| `adid` | string | optional | 사전 등록된 광고 ID. `${AUCTION_AD_ID}` |
| `adomain` | string[] | optional | **광고주 도메인**(브랜드 안전성·경쟁사 차단 검증). 사실상 필수 취급 |
| `bundle` | string | optional | 앱 광고일 때 프로모션 대상 앱 번들 |
| `iurl` | string | optional | 소재 미리보기 이미지 URL(품질 검수용) |
| `cid` | string | optional | 캠페인 ID |
| `crid` | string | optional | **소재(creative) ID** — 검수·중복관리 핵심 |
| `cat` | string[] | optional | 소재의 IAB 카테고리 |
| `attr` | int[] | optional | 소재 속성(요청의 `battr`와 대조) |
| `dealid` | string | optional | 적용한 딜 ID(`pmp.deals[].id`와 매칭) |
| `w`, `h` | int | optional | 소재 크기 |
| `mtype` | int | optional | 소재 타입(2.6): 1=Banner, 2=Video, 3=Audio, 4=Native |
| `dur` | int | optional | 비디오/오디오 소재 길이(초) — Ad Pod 정산용 |
| `slotinpod` | int | optional | pod 내 슬롯 위치 |
| `exp` | int | optional | 소재 유효기간(초) |

> ⚠️ **`adm` vs `nurl` 마크업**: `adm`을 채우면 소재를 응답에 직접 실어 보냅니다(권장).
> `adm`을 비우면, 낙찰 시 거래소가 `nurl`을 호출하고 그 **응답 본문**으로 소재를 받습니다(markup-on-win).
> 후자는 낙찰된 경우에만 소재를 만들므로 효율적이나, 추가 왕복으로 지연이 생깁니다.

---

## 5. 경매 타입 / Auction type (`at`)

거래소가 승자에게 **얼마를 청구할지** 결정하는 규칙. `BidRequest.at`에 옵니다.

| `at` 값 | 의미 | 승자가 내는 값 |
|---|---|---|
| `1` | **First Price** | 자기가 부른 입찰가 그대로 |
| `2` | **Second Price Plus** (기본) | 2등 입찰가 + 최소증분(또는 floor) |
| `500+` | 거래소 정의 커스텀 | 거래소 규칙 |

> ⚠️ **`at=3`은 여기 없습니다.** 고정 딜가(`3`=`bidfloor`가 곧 합의가)는 **`Deal.at`** 에만 존재하는 값입니다([02](02-bidrequest-anatomy.md) §3.1).
> 헤더비딩 보급 이후 시장은 대체로 **1차가(first price)** 로 이동했습니다 — 자세한 배경은 [L3-01](../level-3-advanced/01-auction-pricing-deep.md).

---

## 6. 통지: nurl / burl / lurl

낙찰 이후의 생애주기. **세 통지의 발화 시점이 서로 다르다**는 것이 핵심입니다.

```mermaid
sequenceDiagram
    participant EX as Exchange
    participant W as 승자 Bidder
    participant L as 패자 Bidder
    Note over EX: 경매 종료
    EX->>W: nurl 호출 (낙찰! 정산가=${AUCTION_PRICE})
    EX->>L: lurl 호출 (패찰, 사유=${AUCTION_LOSS})
    Note over EX: ...광고 렌더링...
    Note over EX: 노출이 "과금 가능"으로 확정되면
    EX->>W: burl 호출 (이제 과금)
```

| 통지 | 언제 호출되나 | 의미 |
|---|---|---|
| **`nurl`** (Win notice) | 경매에서 **이겼을 때** | 낙찰 통보 + 정산가 전달. ⚠️ **노출·과금 보장 아님** |
| **`burl`** (Billing notice) | 낙찰 후 **과금 가능 사건 확정 시**(노출/뷰 등) | "이제 실제로 청구" — 거래소가 매출을 잡는 시점. 서버사이드 호출 권장 |
| **`lurl`** (Loss notice) | 입찰이 **졌다고 확정될 때** | 패찰 + **패찰 사유 코드**(`${AUCTION_LOSS}`). 거래소 정책상 미지원일 수 있음 |

> ⚠️ **낙찰 ≠ 과금.** `nurl`은 "경매를 이겼다"일 뿐, 광고가 실제로 보였는지는 `burl`이 말해줍니다.
> 정산·예산 차감 로직은 `nurl`이 아니라 **`burl`** 기준으로 짜는 것이 정확합니다.

---

## 7. 치환 매크로 / Substitution macros

통지 URL과 마크업 안의 `${MACRO}` 자리표시자는 호출 직전 실제 값으로 치환됩니다.

| 매크로 | 치환되는 값 |
|---|---|
| `${AUCTION_ID}` | `BidRequest.id` |
| `${AUCTION_BID_ID}` | `BidResponse.bidid` |
| `${AUCTION_IMP_ID}` | 낙찰된 `imp.id` |
| `${AUCTION_SEAT_ID}` | 낙찰 좌석 ID |
| `${AUCTION_AD_ID}` | `bid.adid` |
| `${AUCTION_PRICE}` | **정산가(clearing price)** — 통화·단위는 입찰가와 동일 |
| `${AUCTION_CURRENCY}` | 입찰 통화(확인용) |
| `${AUCTION_MBR}` | Market Bid Ratio = 정산가 / 입찰가 |
| `${AUCTION_MIN_TO_WIN}` | 이기기 위한 최소가 |
| `${AUCTION_LOSS}` | **패찰 사유 코드**(`lurl`에서만 의미) |

**규칙 요약**
- 형식은 `${MACRO_NAME}`. 값이 없으면 **빈 문자열**로 치환됩니다.
- 거래소는 데이터가 있는 모든 매크로를 마크업·통지 URL 양쪽에서 지원해야 합니다.
- 테스트/감사 렌더링에서 값을 모르면 리터럴 `AUDIT`로 치환합니다.

**가격 암호화** ⚠️
`${AUCTION_PRICE}`가 브라우저까지 노출되는 트래킹 픽셀로 흘러갈 수 있어, 치환 전 값을 암호화/인코딩할 수 있습니다.
매크로명 뒤에 `:코드`를 붙여 요청합니다 — 예: Base64면 `${AUCTION_PRICE:B64}`. 알고리즘 코드는 거래소-입찰자 합의 사항입니다.
(상세는 [L3-01](../level-3-advanced/01-auction-pricing-deep.md).)

---

## 8. 패찰/무입찰 사유 코드 / Loss & No-bid codes ⚠️

- **No-Bid Reason (`BidResponse.nbr`)**: "애초에 입찰 안 한 이유"(예: 1=Technical Error, 2=Invalid Request, 8=Unmatched User).
- **Loss Reason (`${AUCTION_LOSS}`)**: "입찰했는데 진 이유". 코드 목록은 **OpenRTB 3.0**에 정의되어 있습니다
  (흔히 AdCOM에 있다고 오해하지만 아님). 예: `0`=Bid Won, `100`=Below Auction Floor, `102`=Lost to Higher Bid,
  `103`=Lost to a Bid for a Deal.

> 두 코드 체계의 전체 표는 [L3-06 엣지케이스](../level-3-advanced/06-edge-cases.md)에서 정리합니다.

---

## 9. 응답 한 장 요약 / Response cheat sheet

```json
{
  "id": "req-abc-123",
  "cur": "USD",
  "seatbid": [{
    "seat": "buyer-42",
    "bid": [{
      "id": "bid-1", "impid": "1", "price": 2.85,
      "adm": "<VAST>...</VAST>",
      "adomain": ["example-brand.com"], "crid": "creative-9981",
      "mtype": 2, "w": 1920, "h": 1080,
      "nurl": "https://dsp.example/win?p=${AUCTION_PRICE}&imp=${AUCTION_IMP_ID}",
      "burl": "https://dsp.example/bill?p=${AUCTION_PRICE}",
      "lurl": "https://dsp.example/loss?reason=${AUCTION_LOSS}"
    }]
  }]
}
```

---

## 10. 다음으로 / Next

요청·응답·통지를 다 봤습니다. 이제 **실제로 동작하는 전체 예시**를 주석과 함께 읽습니다.
→ **[05 — 실전 JSON 예시 모음](05-worked-examples.md)**
