# Level 3 · 01 — 경매·가격 심화 / Auctions & Pricing Deep Dive

> **이 문서에서 다루는 것**
> 1차가/2차가 경매의 정확한 정산 메커니즘, 헤더비딩이 바꾼 시장 구조, 입찰 셰이딩(bid shading),
> floor의 종류(hard/soft/dynamic/durfloor), 딜(PMP)의 세 유형, 가격 매크로/암호화.
> **선수 지식**: [L2-04 BidResponse와 경매 처리](../level-2-implementation/04-bidresponse-and-auction.md).

---

## 1. 1차가 vs 2차가 / First vs second price

`BidRequest.at`이 정하는 **정산 규칙**. 같은 입찰이라도 승자가 내는 금액이 달라집니다.

세 입찰자가 각각 $5.00, $3.00, $2.00을 부르고 floor가 $1.00일 때:

| 경매 타입 | 승자 | 정산가(clearing price) | 직관 |
|---|---|---|---|
| **2차가 (`at=2`)** | $5.00 입찰자 | **$3.01** (2등가 + $0.01) | "이긴 만큼만 — 2등보다 한 틱 위" |
| **1차가 (`at=1`)** | $5.00 입찰자 | **$5.00** (자기 입찰가) | "부른 값을 그대로 낸다" |

- **2차가(Vickrey)** 의 이론적 매력: 진짜 가치를 그대로 부르는 것이 최적 전략(truthful bidding)이라
  입찰자가 가격을 졸이지 않아도 됩니다.
- 정산가는 통지 매크로 `${AUCTION_PRICE}`로 전달됩니다. `${AUCTION_MBR}`(= 정산가/입찰가)로
  "얼마나 깎여 이겼는지"도 알 수 있습니다.

---

## 2. 왜 시장은 1차가로 갔나 / The shift to first price

2017년 전후, 디스플레이/헤더비딩 시장은 대체로 **1차가**로 이동했습니다. 이유:

```mermaid
graph TD
    HB[헤더비딩 등장] --> PARALLEL[여러 거래소가 동시 경쟁]
    PARALLEL --> OPAQUE["거래소별 2차가가 겹치면<br/>최종 정산 불투명"]
    OPAQUE --> DISTRUST[구매자 불신: 진짜 2등가 맞아?]
    DISTRUST --> FP[1차가로 전환: 규칙이 단순·투명]
```

- 헤더비딩에서는 한 임프레션이 여러 거래소에서 **동시에** 경매됩니다. 각자 2차가를 돌리면
  "거래소 A의 2차가 결과 vs 거래소 B의 2차가 결과"가 또 비교되어, 결국 **이중 2차가**처럼 꼬이고
  최종 정산가를 구매자가 검증하기 어려워집니다.
- 1차가는 "부른 값 = 내는 값"이라 규칙이 단순·투명합니다. 대신 구매자가 **얼마를 부를지**를
  스스로 잘 정해야 하는 부담이 생깁니다 → **bid shading** 등장.

---

## 3. 입찰 셰이딩 / Bid shading

1차가에서 가치 그대로($5.00) 부르면 **2등가($3.00)와의 차액만큼 과지불**하게 됩니다(승자의 저주).
그래서 구매자(또는 거래소가 제공하는 도구)는 "이길 만한 최소가"를 추정해 **입찰을 살짝 낮춥니다.**

- 예: 가치는 $5.00이지만, 과거 데이터로 "$3.20이면 이긴다"고 추정 → $3.30에 입찰.
- 거래소가 제공하는 `${AUCTION_MIN_TO_WIN}`(이기기 위한 최소가) 신호가 셰이딩 모델 학습에 쓰입니다.
- 셰이딩은 1차가 환경에서 **구매 효율을 지키는 핵심 기술**이 되었습니다.

---

## 4. Floor(최저가)의 종류 / Types of floors

`bidfloor`는 하나의 숫자지만, **운영 방식**에 따라 의미가 갈립니다.

| 종류 | 설명 |
|---|---|
| **Hard floor** | 이 값 미만은 **무조건 탈락**. `bidfloor`의 기본 의미 |
| **Soft floor** | 미달 입찰도 받아주되 조건부로 통과시키는 매체측 내부 정책(스펙 필드가 아니라 운영 개념) |
| **Dynamic floor** | 트래픽·수요에 따라 floor를 **실시간으로 조정**(수익 최적화). 거래소/SSP 기능 |
| **Deal floor** | 딜에 적용되는 별도 최저가(`deal.bidfloor`) |
| **Duration floor** | 비디오/오디오에서 **길이 구간별** 최저가(`durfloors`, 2.6-202309) |

### 4.1 DurFloor — 길이 기반 최저가 (CTV)

CTV에서 "30초 광고는 15초보다 비싸야 한다"를 표현합니다.

```jsonc
"video": {
  "durfloors": [
    {"mindur": 1,  "maxdur": 15, "bidfloor": 10.0},
    {"mindur": 16, "maxdur": 30, "bidfloor": 18.0}
  ]
}
```

- `mincpmpersec`(초당 최소 CPM)와 함께 길이 기반 가격 정책을 구성합니다.

---

## 5. 딜(PMP)의 세 유형 / Three deal types

`pmp`/`Deal`은 단순 비공개 경매를 넘어, 보장·우선권의 스펙트럼을 표현합니다.

```mermaid
graph LR
    OA[Open Auction<br/>공개 경매] --> PA[Private Auction<br/>비공개 경매]
    PA --> PD[Preferred Deal<br/>우선 거래]
    PD --> PG[Programmatic Guaranteed<br/>프로그래매틱 보장]
    classDef l fill:#eef;
    class OA,PA,PD,PG l;
```

| 유형 | 가격 | 우선권/보장 | OpenRTB 표현 |
|---|---|---|---|
| **Private Auction** | 경매 | 초대된 구매자만 입찰 | `pmp.private_auction=1` + `deals[]` |
| **Preferred Deal** | 합의 고정가 | 공개 경매 전 **먼저 살 기회**(non-guaranteed) | `deal.at=3`(고정가) + 합의 floor |
| **Programmatic Guaranteed** | 합의 고정가 | **물량 보장** + 최우선 | `deal.at=3`, 보통 별도 보장 워크플로 |

> ⚠️ `deal.at=3`은 "`bidfloor` 값이 곧 합의된 고정 거래가"라는 뜻. 최상위 `BidRequest.at`에는 `3`이 없습니다.
> `deal.wseat`으로 이 딜에 입찰 가능한 좌석을 한정합니다.

---

## 6. 정산가의 여정과 가격 암호화 / Clearing price & encryption

낙찰 후 정산가(`${AUCTION_PRICE}`)는 통지·트래킹을 타고 여러 시스템으로 흐릅니다.
일부는 **브라우저/기기**까지 도달하는 픽셀에 실릴 수 있어, 경쟁사 노출·가격 역추론을 막으려 **암호화**합니다.

- 매크로 뒤에 `:코드`를 붙여 인코딩 요청: `${AUCTION_PRICE:B64}` (Base64).
- 알고리즘/키는 거래소-입찰자 **사전 합의**. 스펙은 알고리즘을 규정하지 않습니다.
- 흔한 구현: 가격을 대칭키로 암호화 + 위변조 방지용 HMAC → URL-safe Base64. 수신측이 복호화해 정산.

```mermaid
graph LR
    EX[Exchange: 정산가 산출] --> ENC["암호화 + 인코딩"]
    ENC --> PIXEL["마크업/픽셀 (브라우저 도달 가능)"]
    PIXEL --> BUYER[Buyer 서버: 복호화 → 정산]
```

---

## 7. 헤더비딩의 구조 / Header bidding shapes

- **Waterfall(폭포수)**: 거래소들에 **순차**로 물어봄. 단순하지만 느리고 수익 손실.
- **Header bidding(병렬)**: 페이지 헤더에서 **여러 SSP/거래소에 동시** 호출 → 최고가를 애드서버로 넘김.
  매체 수익↑, 지연·복잡도↑. OpenRTB 2.5가 "이 요청이 헤더비딩 기원"임을 알리는 신호를 추가.
- **Server-side(서버사이드 헤더비딩)**: 클라이언트 부담을 줄이려 입찰을 서버에서 수행(예: Prebid Server).
  이때 **공급 경로가 길어져** `schain`/`sellers.json` 투명성이 더 중요해집니다([L3-04](04-supply-chain.md)).

---

## 8. 한 장 요약 / Cheat sheet

- `at=1`(1차가): 부른 값 = 내는 값. 현재 디스플레이 주류. 셰이딩 필요.
- `at=2`(2차가): 2등가+α. truthful bidding. CTV/일부에서 잔존.
- `deal.at=3`: 고정 딜가. (BidRequest.at엔 없음)
- floor: hard(절대) / soft(조건) / dynamic(실시간) / durfloor(길이별).
- `${AUCTION_PRICE}`는 암호화 가능(`:B64` 등, 합의 기반).

---

## 9. 다음으로 / Next

가격을 정복했으니, 입찰 전 반드시 점검해야 할 **규제 신호**로 갑니다.
→ **[02 — 프라이버시와 규제](02-privacy-regulatory.md)**
