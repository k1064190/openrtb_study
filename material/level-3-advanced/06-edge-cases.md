# Level 3 · 06 — 엣지케이스와 베스트 프랙티스 / Edge Cases & Best Practices

> **이 문서에서 다루는 것**
> 무입찰(`nbr`)·패찰(loss reason) 코드 전체 표, 테스트 플래그, 멀티 임프레션, 그리고
> 현업에서 발을 헛디디기 쉬운 함정 모음 + 입찰자/거래소 베스트 프랙티스.
> **선수 지식**: Level 2~3 전반.

---

## 1. No-Bid Reason 코드 / `BidResponse.nbr`

"애초에 입찰하지 않은 이유". `seatbid` 없이 `nbr`만 보낼 수 있습니다([L2-01 §4](../level-2-implementation/01-protocol-basics.md#4-무입찰-처리--no-bid-handling-)).

| 코드 | 의미 |
|---|---|
| 0 | Unknown Error |
| 1 | Technical Error |
| 2 | Invalid Request |
| 3 | Known Web Spider |
| 4 | Suspected Non-Human Traffic |
| 5 | Cloud/Data Center/Proxy IP |
| 6 | Unsupported Device |
| 7 | Blocked Publisher or Site |
| 8 | Unmatched User |
| 9 | Daily Reader Cap Met |
| 10 | Daily Domain Cap Met |

> 진단·로깅이 필요 없으면 **HTTP 204**가 더 효율적입니다. `nbr`은 분석 가치가 있을 때 사용.

---

## 2. Loss Reason 코드 / `${AUCTION_LOSS}`

"입찰했는데 진 이유". `lurl` 통지의 `${AUCTION_LOSS}` 매크로로 전달됩니다.
⚠️ 이 목록은 **OpenRTB 3.0** 문서에 정의되어 있습니다(AdCOM 아님).

| 코드 | 의미 | 코드 | 의미 |
|---|---|---|---|
| 0 | Bid Won | 100 | Bid was Below Auction Floor |
| 1 | Internal Error | 101 | Bid was Below Deal Floor |
| 2 | Impression Opportunity Expired | 102 | **Lost to Higher Bid** |
| 3 | Invalid Bid Response | 103 | Lost to a Bid for a Deal |
| 4 | Invalid Deal ID | 104 | Buyer Seat Blocked |
| 5 | Invalid Auction ID | 200 | Creative Filtered – General/Unknown |
| 6 | Invalid Advertiser Domain | 201 | Creative Filtered – Pending Processing |
| 7 | Missing Markup | 202 | Creative Filtered – Disapproved |
| 8 | Missing Creative ID | 203 | Creative Filtered – Size Not Allowed |
| 9 | Missing Bid Price | 204 | Creative Filtered – Incorrect Format |
| 10 | Missing Min. Creative Approval Data | 205 | Creative Filtered – Advertiser Exclusions |

- 200번대는 계속됩니다: 206 App Store ID 제외, 207 Not Secure, 208 언어 제외, 209 카테고리 제외,
  210 소재 속성 제외, 211 광고 타입 제외, 212 애니메이션 과길이, 213 딜 미허용, 214 잘못된 SKAdNetwork, 215 앱 번들 제외.
- **500+** = 거래소 정의값.

> ⚠️ **자주 틀리는 코드**: `100`=Below Auction Floor, `102`=Lost to Higher Bid.
> (`102`를 "floor 미달"로 적은 자료가 흔한데 틀립니다. `1`도 "lost to higher bid"가 아니라 Internal Error.)

---

## 3. 테스트 플래그 / `BidRequest.test`

- `test=1`이면 **과금·집계 금지** 모드. 연동 검증·디버깅용 트래픽.
- 입찰자는 `test=1` 트래픽을 실제 캠페인 예산에 반영하면 안 됩니다.
- 마크업 렌더링 시 값이 불명확하면 매크로를 리터럴 `AUDIT`으로 치환(품질 검수용).

---

## 4. 멀티 임프레션 / Multiple impressions

한 `BidRequest`에 `imp`가 여러 개일 수 있습니다(예: CTV Ad Pod, 한 페이지의 여러 슬롯).

- 입찰자는 응답에서 **각 `bid.impid`** 로 어느 임프레션에 대한 입찰인지 명시해야 합니다.
- `SeatBid.group=1`이면 그 묶음은 **전부 함께** 낙찰되거나 전부 탈락(all-or-nothing).
- Ad Pod에서는 `podid`/`slotinpod`/`dur`로 슬롯 구성·중복(`poddedupe`)을 관리합니다([L2-03 §2.1](../level-2-implementation/03-impression-formats.md#21-ad-pod--ctv의-핵심-26)).

---

## 5. 자주 틀리는 함정 모음 / Common pitfalls ⚠️

| 함정 | 바로잡기 |
|---|---|
| 낙찰(`nurl`) = 과금으로 처리 | **과금은 `burl`** 기준. `nurl`은 노출/과금을 보장하지 않음 |
| `at=3`을 BidRequest에서 찾음 | `3`(고정 딜가)은 **`Deal.at`** 에만 존재. 최상위 `at`은 1/2/500+ |
| `native.request`를 객체로 넣음 | **JSON을 문자열로 인코딩한 값**이어야 함. 응답 `adm`도 마찬가지 |
| `adm` 비웠는데 `nurl`도 없음 | 소재 전달 경로가 없음. `adm` 채우거나 `nurl`로 markup-on-win |
| HTTPS 페이지에 비보안 소재 | `imp.secure=1`이면 마크업·트래킹 **전부 HTTPS** |
| GDPR=1인데 동의 없음 → 일단 입찰 | 동의 없음은 **opt-out으로 간주** — 식별자 미사용 |
| Loss code를 AdCOM에서 찾음 | 목록은 **OpenRTB 3.0** 문서에 있음 |
| 가격을 절대값으로 오해 | `price`/`bidfloor`는 **CPM(1,000회 노출당)** |
| 새 신호를 `ext`에서만/1급에서만 찾음 | 전환기엔 **둘 다** 존재(예: GPP, schain, DSA) |
| `tmax`를 그대로 연산 예산으로 사용 | `tmax`에서 **네트워크 왕복(RTT)을 빼고** 내부 예산을 잡아야 함 |
| `bidfloorcur`와 `cur` 혼동 | floor 통화는 `bidfloorcur`, 응답 입찰가 통화는 `BidResponse.cur` |
| 무입찰에 큰 JSON 응답 | 대량 무입찰은 **HTTP 204**가 효율적 |

---

## 6. 베스트 프랙티스 / Best practices

### 입찰자(DSP) 관점
- **저지연 최우선**: `tmax` − RTT 안에 끝나도록. 늦은 정답보다 제때의 무입찰.
- `adomain`/`crid`를 **항상** 채워 브랜드 안전성·검수·중복관리를 돕는다.
- 프라이버시 신호를 **입찰 게이트**로 먼저 평가([L3-02 §7](02-privacy-regulatory.md#7-입찰-전-점검-흐름--pre-bid-privacy-gate)). 불명확하면 보수적으로.
- 1차가 환경에선 **bid shading**으로 과지불을 줄인다([L3-01 §3](01-auction-pricing-deep.md#3-입찰-셰이딩--bid-shading)).
- 정산·예산 차감은 `nurl`이 아니라 **`burl`** 기준으로.

### 거래소(Exchange/SSP) 관점
- 데이터가 있는 **모든 매크로**를 마크업·통지에서 지원(없으면 빈 문자열).
- `${AUCTION_PRICE}`가 클라이언트로 흐르면 **암호화**(`:B64` 등 합의 기반)로 가격 보호.
- `schain`을 **완전하게**(`complete=1`) 전달하고 `sellers.json`을 최신으로 유지([L3-04](04-supply-chain.md)).
- `nbr`/loss reason을 성실히 회신해 파트너가 트래픽 품질을 개선하도록 한다.
- 버전 협상(`x-openrtb-version`)과 지원 미디어/통화/`ext`를 문서로 명확히.

### 공통
- **항상 원문 스펙을 1차 출처로**: 열거값·신규 필드는 버전마다 바뀝니다.
- `ext`로 시작된 신호가 1급으로 승격되는 전환기를 항상 의식한다.

---

## 7. 학습 마무리 / Wrap-up

여기까지 오셨다면 OpenRTB의 입문 → 실무 → 심화를 한 바퀴 돈 것입니다. 핵심을 한 문장으로:

> **"SSP가 BidRequest를 뿌리고 → DSP가 (규제·식별자·가격을 따져) BidResponse로 답하고 →
> 거래소가 경매로 승자를 골라 → 광고가 떠서 → nurl/burl/lurl로 정산하며, 그 모든 경로를 schain이 증명한다."**

복습은 **[시각 자료(visual/index.html)](../visual/index.html)** 로, 정확한 디테일은 항상
[README의 권위 있는 출처](../../README.md#권위-있는-출처--authoritative-sources)에서 원문을 확인하세요.

---

## 8. 더 볼 것 / Further reading

- 처음으로 돌아가 큰 그림 다시 잡기 → [L1-00 개요](../level-1-foundations/00-overview.md)
- 실제 메시지 조립 다시 보기 → [L2-05 실전 예시](../level-2-implementation/05-worked-examples.md)
- IAB 원문 스펙 → [README 출처 목록](../../README.md#권위-있는-출처--authoritative-sources)
