# Level 1 · 02 — 한 번의 입찰, 100ms의 여정 / The Bid Flow

> **이 문서에서 다루는 것**
> 사용자가 앱/페이지를 여는 순간부터 광고가 화면에 뜨고 과금되기까지,
> OpenRTB 메시지가 어떤 순서로 오가는지 **시간 순서대로** 따라갑니다.
> **선수 지식**: [01-생태계](01-rtb-ecosystem.md)의 등장인물.

---

## 1. 전체 시퀀스 / The full sequence

아래 전 과정이 보통 **100밀리초(0.1초) 안에** 끝납니다. 사용자는 광고가 "그냥 떠 있었다"고 느끼지만,
그 찰나에 실시간 경매 한 판이 통째로 돌아간 것입니다.

```mermaid
sequenceDiagram
    autonumber
    participant U as 사용자/기기<br/>User
    participant P as 매체<br/>Publisher
    participant S as SSP / Exchange
    participant D1 as DSP A
    participant D2 as DSP B

    U->>P: ① 앱/페이지 열기 (광고 자리 발생)
    P->>S: ② Ad Request (이 자리 팔아줘)
    S->>D1: ③ BidRequest (살래?)
    S->>D2: ③ BidRequest (살래?)
    Note over D1,D2: ④ 각 DSP가 가치 판단 + 입찰가 계산
    D1-->>S: ⑤ BidResponse: 1,000원
    D2-->>S: ⑤ BidResponse: 1,200원
    Note over S: ⑥ 경매 진행 → 승자 결정 (DSP B)
    S-->>P: ⑦ 승자의 광고 소재(adm) 전달
    P-->>U: ⑧ 광고 렌더링 (화면에 노출)
    S->>D2: ⑨ 낙찰 통지 (nurl) + 패찰 통지(lurl)→DSP A
    Note over U,D2: ⑩ 노출 확정 시 과금 통지 (burl)
```

---

## 2. 단계별 풀이 / Step by step

### ① 광고 자리 발생
사용자가 뉴스 앱을 엽니다. 기사 사이에 배너 칸 하나가 화면에 그려질 차례가 됩니다.
이 "노출 기회" 하나가 곧 경매에 올라갈 **임프레션(impression)** 입니다.

### ② Ad Request — 매체 → SSP
매체(앱 SDK/웹 태그)가 SSP에 "이런 자리 났으니 팔아줘"라고 알립니다.
이 단계는 OpenRTB가 아니라 매체-SSP 간 자체 방식일 수 있습니다. OpenRTB는 다음 단계부터.

### ③ BidRequest — SSP/Exchange → DSP들
SSP/Exchange가 **OpenRTB BidRequest**를 만들어 연결된 여러 DSP에 **동시에** 뿌립니다.
이 메시지 한 덩어리에 경매에 필요한 모든 정보가 담깁니다:

- **무엇을 파는가**: `imp`(임프레션) — 배너냐 비디오냐, 크기, 최저가(`bidfloor`)
- **어디인가**: `site` 또는 `app` — 어떤 매체/페이지인가, 카테고리
- **누구에게**: `user`, `device`, `geo` — 사용자/기기/위치(개인정보 규제 범위 내)
- **규제 신호**: `regs` — GDPR/CCPA 등 적용 여부

> 이 객체들의 상세 구조가 [Level 2-02 BidRequest 해부](../level-2-implementation/02-bidrequest-anatomy.md)의 주제입니다.

### ④ 가치 판단 + 입찰가 계산 (DSP 내부)
각 DSP는 받은 정보를 보고 1ms 단위로 판단합니다.
"이 사용자가 우리 캠페인 타겟인가? 예산 남았나? 그럼 임프레션 하나에 얼마까지 낼까?"
이 판단 로직(예측 모델·예산 페이싱·브랜드 안전성 필터)이 DSP의 경쟁력입니다.

### ⑤ BidResponse — DSP → SSP/Exchange
사겠다고 결정한 DSP가 **OpenRTB BidResponse**로 답합니다. 핵심은:

- `price` — 입찰가 (CPM, 1,000회 노출 기준 가격)
- `adm` — 실제로 띄울 **광고 소재(ad markup)**, 또는 이를 받아올 `nurl`
- `adomain` — 광고주 도메인(브랜드 안전성 검증용), `crid` — 소재 ID 등

사지 않을 DSP는 응답을 비우거나 `nbr`(no-bid reason) 코드만 보냅니다.

> 상세는 [Level 2-04 BidResponse와 경매 처리](../level-2-implementation/04-bidresponse-and-auction.md).

### ⑥ 경매 진행 → 승자 결정
SSP/Exchange가 들어온 입찰들을 모아 경매 규칙(`at` 필드: 1=1st price, 2=2nd price)에 따라
승자를 정합니다. 최저가(floor) 미달, 브랜드/카테고리 차단 등에 걸린 입찰은 탈락합니다.

> 1st price vs 2nd price의 차이는 입문에선 "둘 다 최고가가 이기되, 실제로 내는 금액 계산법이 다르다"
> 정도로 충분합니다. 깊은 설명은 [Level 3-01](../level-3-advanced/01-auction-pricing-deep.md).

### ⑦~⑧ 소재 전달 → 렌더링
승자의 광고 소재(`adm`)가 매체로 전달되고, 사용자 화면의 그 칸에 실제로 그려집니다(rendering).
사용자가 광고를 보게 되는 순간입니다.

### ⑨ 낙찰/패찰 통지 (nurl / lurl)
- **`nurl`**(win notice): 이긴 DSP에게 "당신이 낙찰됐다"고 알림. 정산가(clearing price)도 매크로로 전달.
- **`lurl`**(loss notice): 진 DSP에게 "졌다 + 패찰 이유(loss reason)"를 알림(거래소 정책에 따라 선택).

> ⚠️ **흔한 오해**: "낙찰(win) = 과금"이 아닙니다. 낙찰은 경매를 이긴 것일 뿐,
> 광고가 실제로 노출·집계됐다는 보장은 아닙니다.

### ⑩ 과금 통지 (burl)
광고가 실제로 노출되어 **과금 가능한 사건(billable event)** 이 확정되면
거래소가 **`burl`**(billing notice)을 호출합니다. 이때 비로소 "돈이 실제로 청구"됩니다.
낙찰(nurl) 이후, 노출이 확인된 뒤에 일어나는 별개의 단계입니다.

> nurl·burl·lurl의 정확한 정의와 발화 시점은
> [Level 2-04](../level-2-implementation/04-bidresponse-and-auction.md)에서 표로 정리합니다.

---

## 3. 왜 100ms인가 / The latency budget

사용자는 페이지가 느리면 떠납니다. 그래서 전체 경매에 주어진 시간 예산은 극도로 빡빡합니다.

- BidRequest에는 **`tmax`** 필드가 있어 "이 시간(ms) 안에 응답 안 하면 입찰 무효"를 알립니다.
  흔히 100~300ms 수준.
- 이 시간 안에 SSP는 수십~수백 개 DSP에 요청을 뿌리고, 각 DSP는 자체 모델을 돌려 입찰가를 내고,
  거래소는 승자를 정해야 합니다.
- 그래서 OpenRTB 구현은 **저지연(low-latency)·고처리량(high-throughput)** 이 생명입니다.
  초당 수백만 건의 요청을 다루는 시스템도 흔합니다.

```mermaid
gantt
    title 100ms 타임 버짓 예시 (개념도)
    dateFormat SSS
    axisFormat %Lms
    section 흐름
    BidRequest 전파      :a1, 000, 20ms
    DSP 입찰 계산        :a2, after a1, 50ms
    BidResponse 수집     :a3, after a2, 15ms
    경매·승자 결정       :a4, after a3, 15ms
```

---

## 4. 이 흐름을 머릿속에 고정하기 / Anchor

앞으로 나오는 모든 디테일은 결국 이 한 문장의 살을 붙이는 것입니다:

> **"SSP가 BidRequest를 뿌리면 → DSP들이 BidResponse로 값을 부르고 → 거래소가 승자를 골라
> → 광고가 떠서 → 통지(nurl/burl/lurl)가 오간다."**

Level 2부터는 이 각 단계의 **메시지 내부**를 필드 단위로 열어봅니다.

---

## 5. 다음으로 / Next

- 모르는 약어가 쌓였다면 → **[03 — 핵심 용어 사전](03-glossary.md)** 으로 정리
- 메시지 내부를 본격적으로 열어보려면 → **[Level 2-01 프로토콜 기본기](../level-2-implementation/01-protocol-basics.md)**
