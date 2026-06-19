# Level 1 · 01 — RTB 생태계와 등장인물 / The RTB Ecosystem

> **이 문서에서 다루는 것**
> RTB 거래에 등장하는 주요 플레이어(광고주·DSP·Ad Exchange·SSP·매체·DMP·Ad Server)가
> 각각 무슨 일을 하는지, 그리고 돈과 데이터가 어디로 흐르는지.
> **선수 지식**: [00-개요](00-overview.md)를 먼저 읽으면 좋습니다.

---

## 1. 큰 그림 / The map

광고 거래는 "광고주 → 매체"로 돈이 흐르는 한 줄짜리 길이지만,
그 사이에 여러 중개 시스템이 끼어 있습니다. 먼저 전체 지도를 보고, 하나씩 뜯어봅니다.

```mermaid
graph LR
    ADV[광고주<br/>Advertiser] --> DSP[DSP<br/>수요 측 플랫폼]
    DSP <-->|OpenRTB| EX[Ad Exchange<br/>광고 거래소]
    EX <-->|OpenRTB| SSP[SSP<br/>공급 측 플랫폼]
    SSP --> PUB[매체<br/>Publisher<br/>앱·웹사이트]
    PUB --> USER([사용자<br/>User])

    DMP1[DMP / 데이터] -.타겟팅 데이터.-> DSP
    DMP2[DMP / 데이터] -.청중 데이터.-> SSP

    classDef buy fill:#dbeafe,stroke:#2563eb;
    classDef sell fill:#dcfce7,stroke:#16a34a;
    classDef neutral fill:#fef9c3,stroke:#ca8a04;
    class ADV,DSP buy;
    class SSP,PUB sell;
    class EX neutral;
```

> **방향 감각**: 화면 왼쪽이 **사는 쪽(buy-side, 수요)**, 오른쪽이 **파는 쪽(sell-side, 공급)**.
> 돈은 왼→오로 흐르고, "광고 자리(impression)"는 오→왼으로 흘러갑니다.
> OpenRTB 메시지가 오가는 지점은 주로 **DSP ↔ Exchange ↔ SSP** 구간입니다.

---

## 2. 등장인물 / The players

### 파는 쪽 (Sell-side)

**Publisher (매체/퍼블리셔)**
광고를 실어줄 지면을 가진 주체. 뉴스 사이트, 게임 앱, 유튜브 같은 동영상 서비스,
CTV(스마트TV) 등. "광고 자리(inventory, 인벤토리)"의 원천 소유자입니다.

**SSP (Supply-Side Platform, 공급 측 플랫폼)**
매체를 대신해 인벤토리를 **최대한 비싸게 파는** 자동화 시스템.
여러 거래소·구매자에게 동시에 임프레션을 내놓고, 들어온 입찰 중 매체에 가장 유리한 것을 고릅니다.
매체 입장의 "판매 대행사" 겸 수익 최적화 도구.

### 중립 / 시장

**Ad Exchange (광고 거래소)**
사는 쪽과 파는 쪽이 만나는 **장터(marketplace)**. 임프레션 경매를 실제로 주재합니다.
"BidRequest를 구매자들에게 뿌리고, 들어온 BidResponse 중 승자를 정하는" 곳.
역사적으로 SSP와 Exchange는 구분됐지만, 오늘날 많은 회사가 둘을 합쳐 제공하기 때문에
**실무에서는 SSP/Exchange를 거의 한 덩어리로 부르기도 합니다.**

### 사는 쪽 (Buy-side)

**DSP (Demand-Side Platform, 수요 측 플랫폼)**
광고주를 대신해 임프레션을 **싸고 효율적으로 사는** 자동화 시스템.
들어온 BidRequest를 보고 "이 사용자/지면이 우리 캠페인 목표에 맞나? 맞으면 얼마까지?"를
밀리초 안에 판단해 입찰합니다. 사는 쪽의 핵심 두뇌.

**Advertiser (광고주)**
실제로 광고를 내보내고 돈을 내는 주체. 브랜드, 또는 그들을 대행하는 광고대행사(agency).
DSP에 "예산·목표·타겟"을 설정해두면 DSP가 알아서 인벤토리를 사들입니다.

### 데이터 / 보조

**DMP (Data Management Platform, 데이터 관리 플랫폼)**
사용자를 "자동차에 관심 있는 30대" 같은 세그먼트로 분류·관리하는 데이터 창고.
DSP에는 타겟팅용 데이터를, SSP에는 인벤토리 가치를 높이는 청중 데이터를 공급합니다.
OpenRTB 메시지의 `User.data` / `Data` / `Segment` 객체가 이 데이터를 실어 나릅니다.

**Ad Server (애드 서버)**
실제 광고 소재(creative)를 저장하고, 낙찰된 자리에 광고를 **실제로 띄우고(serving)**
노출·클릭을 집계하는 시스템. 광고주 쪽 애드서버와 매체 쪽 애드서버가 따로 있습니다.

---

## 3. 돈은 어떻게 흐르나 / Follow the money

광고주가 낸 1,000원이 매체에 그대로 가지 않습니다. 중간 플레이어들이 수수료를 떼는데,
이 "중간 마진의 합"을 업계에서 **ad tech tax(애드텍 세금)** 라고 부릅니다.

```mermaid
graph LR
    A["광고주 지불<br/>1,000원"] --> B["DSP 수수료"]
    B --> C["Exchange/SSP 수수료"]
    C --> D["데이터·인증 비용"]
    D --> E["매체 실수령<br/>≈ 500~700원"]
```

- 경로가 불투명하거나 중개자가 많을수록 매체 실수령액이 줄고, 사기·스푸핑 위험도 커집니다.
- 그래서 **"공급 경로 투명성(supply path)"** 이 중요해졌고, OpenRTB에 이를 기록하는
  `schain`(SupplyChain) 객체와 `sellers.json`/`ads.txt` 같은 보조 표준이 도입됐습니다.
  → 자세히는 [Level 3-04 공급망 투명성](../level-3-advanced/04-supply-chain.md)

---

## 4. "헤더비딩"은 어디에 끼는가 / Where header bidding fits

입문 단계에서 자주 듣게 되는 용어. **헤더비딩(Header Bidding)** 은 매체가
*하나의* 거래소에만 순차적으로 물어보는 대신, **여러 SSP/거래소에 동시에** 임프레션을
내놓아 경쟁을 붙이는 기법입니다. 매체 수익을 끌어올리려는 sell-side의 전략이죠.

OpenRTB 2.5에서 "이 요청이 헤더비딩에서 왔다"는 신호 지원이 추가됐습니다.
지금은 입찰이 *여러 경로로 동시에* 일어날 수 있다는 점만 기억하세요.
상세 메커니즘은 [Level 3-01 경매·가격 심화](../level-3-advanced/01-auction-pricing-deep.md)에서 다룹니다.

---

## 5. 한 장 요약 / Cheat sheet

| 약어 | 풀이 | 누구 편? | 핵심 역할 |
|---|---|---|---|
| **DSP** | Demand-Side Platform | 광고주(buy) | 임프레션을 싸게 산다 (입찰 판단) |
| **SSP** | Supply-Side Platform | 매체(sell) | 인벤토리를 비싸게 판다 (수익 최적화) |
| **Ad Exchange** | — | 중립 | 경매 장터를 운영한다 |
| **DMP** | Data Management Platform | 양쪽 | 사용자 데이터를 분류·공급한다 |
| **Ad Server** | — | 양쪽 | 실제 광고를 띄우고 집계한다 |
| **Publisher** | — | 매체(sell) | 광고 자리(인벤토리)를 소유한다 |

---

## 6. 다음으로 / Next

이제 누가 누구인지 알았으니, 이들 사이에서 **메시지가 실제로 어떤 순서로 오가는지**
시간 순서대로 따라가 봅시다. → **[02 — 한 번의 입찰, 100ms의 여정](02-bid-flow.md)**
