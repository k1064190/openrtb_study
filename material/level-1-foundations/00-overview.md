# Level 1 · 00 — 개요와 학습 경로 / What is OpenRTB

> **이 문서에서 다루는 것**
> OpenRTB가 무엇인지, 왜 생겼는지, "프로그래매틱"·"RTB"·"OpenRTB"가 어떻게 다른지,
> 그리고 이 자료 전체를 어떤 순서로 읽으면 좋은지.
> **선수 지식 없음.** 광고 업계가 처음이어도 읽을 수 있습니다.

---

## 1. 한 문장 정의 / One-sentence definition

**OpenRTB는 "온라인 광고 한 칸을 실시간 경매로 사고팔 때, 사는 쪽과 파는 쪽이 주고받는 메시지의 표준 규격"** 입니다.

- **사는 쪽 (buy-side)**: 광고를 띄우고 싶은 광고주를 대신하는 시스템 → 보통 **DSP**
- **파는 쪽 (sell-side)**: 광고 자리를 가진 매체(앱·웹사이트)를 대신하는 시스템 → 보통 **SSP / Ad Exchange**
- **표준 규격 (protocol)**: 누가 어떤 광고 자리를 파는지(요청), 얼마에 어떤 광고를 사겠다는지(응답)를
  **JSON 한 덩어리**로 표현하는 공통 약속

즉 OpenRTB는 프로그래밍 라이브러리도, 제품도 아닙니다. **"메시지 포맷 + 주고받는 규칙"** 을 적은 문서(스펙)입니다.

---

## 2. 왜 필요한가 / The problem it solves

OpenRTB 이전에는 광고를 사고파는 양쪽이 **각자 다른 방식**으로 대화했습니다.
DSP가 SSP A와 연동하려면 A 전용 코드를, SSP B와 연동하려면 B 전용 코드를 따로 짜야 했죠.
연동 대상이 N개면 NxM 짝의 맞춤 연동이 생기는 **"통합 지옥(integration hell)"** 입니다.

OpenRTB는 이 문제를 **공통어(common language)** 로 풉니다.
모두가 같은 메시지 포맷을 쓰기로 약속하면, DSP는 한 번만 "OpenRTB를 말할 줄 알면" 되고
OpenRTB를 지원하는 어떤 SSP와도 연동됩니다. 마치 HTTP가 있어서 어떤 브라우저든
어떤 웹서버와 통신할 수 있는 것과 같은 원리입니다.

```mermaid
graph LR
    subgraph "OpenRTB 이전 / Before"
        A1[DSP A] -- 전용연동 --> B1[SSP 1]
        A1 -- 전용연동 --> B2[SSP 2]
        A2[DSP B] -- 전용연동 --> B1
        A2 -- 전용연동 --> B2
    end
    subgraph "OpenRTB 이후 / After"
        C1[DSP A] -- OpenRTB --> X((공통 규격))
        C2[DSP B] -- OpenRTB --> X
        X -- OpenRTB --> D1[SSP 1]
        X -- OpenRTB --> D2[SSP 2]
    end
```

---

## 3. 헷갈리는 3개 용어 정리 / Programmatic vs RTB vs OpenRTB

이 세 단어는 같이 등장하지만 **층위가 다릅니다.** 포함 관계로 이해하세요.

| 용어 | 무엇인가 | 비유 |
|---|---|---|
| **Programmatic** (프로그래매틱) | 사람이 수기로 협상하지 않고 **소프트웨어가 자동으로** 광고를 사고파는 방식 전체를 가리키는 가장 넓은 개념. RTB 외에 직접거래 자동화(Programmatic Direct)도 포함. | "전자상거래" |
| **RTB** (Real-Time Bidding, 실시간 입찰) | 프로그래매틱의 한 방식. 광고 노출 **한 건 한 건을 실시간 경매**로 거래. 보통 100ms 이내. | "실시간 경매 사이트" |
| **OpenRTB** | RTB를 실제로 구현할 때 쓰는 **표준 메시지 규격**. IAB Tech Lab이 관리. | "그 경매 사이트가 쓰는 표준 양식" |

> 한 줄 요약: **Programmatic ⊃ RTB ⊃ (그 구현 규격인) OpenRTB**

---

## 4. 거래되는 "상품"은 무엇인가 / What is actually sold

경매에 올라오는 상품은 물건이 아니라 **"impression(임프레션)"**, 즉
**광고 한 번 노출될 기회** 입니다.

당신이 뉴스 앱을 열어 기사 사이의 빈 배너 칸이 화면에 뜨는 그 순간,
"이 사용자에게, 이 위치에, 지금 광고 한 번 띄울 권리"가 하나의 상품이 되어
0.1초짜리 경매에 부쳐집니다. 가장 높은 값을 부른 광고주의 광고가 그 칸을 차지합니다.

핵심은 **단순히 '자리'를 파는 게 아니라 '누가 보는지'까지 묶어서 판다**는 점입니다.
같은 배너 칸이라도 "서울의 30대, 자동차에 관심"인 사용자에게 노출되는 임프레션은
익명의 사용자에게 노출되는 것보다 비쌉니다. 그래서 OpenRTB 메시지에는
지면 정보뿐 아니라 사용자·기기·맥락 정보가 함께 담깁니다(Level 2에서 상세히).

---

## 5. 두 개의 메시지 / The two messages

OpenRTB 거래의 99%는 단 두 종류의 메시지로 이뤄집니다. 이 자료 전체가 사실상 이 둘의 해설입니다.

| 메시지 | 방향 | 내용 | 상세 |
|---|---|---|---|
| **BidRequest** | SSP/Exchange → DSP | "이런 지면/사용자/맥락에 광고 한 칸 났다. 살 사람?" | [Level 2-02](../level-2-implementation/02-bidrequest-anatomy.md) |
| **BidResponse** | DSP → SSP/Exchange | "내가 OO원에, 이 광고 소재(adm)로 사겠다." | [Level 2-04](../level-2-implementation/04-bidresponse-and-auction.md) |

```mermaid
sequenceDiagram
    participant SSP as SSP / Exchange (파는 쪽)
    participant DSP as DSP (사는 쪽)
    SSP->>DSP: BidRequest (이런 자리 났음, 살래?)
    DSP-->>SSP: BidResponse (1000원에 이 광고로 살게)
    Note over SSP,DSP: 보통 전체가 100ms 안에 끝남
```

---

## 6. 버전 한눈에 / Versions at a glance

자세한 이력은 [Level 3-05](../level-3-advanced/05-openrtb3-adcom.md)에서 다루지만, 입문 단계에서 알아둘 것:

- **2.5 (2016/2017)** — 헤더비딩, 과금/패찰 통지 등. 오랫동안 사실상 표준이었음.
- **2.6 (2022~)** — **CTV(커넥티드 TV) 광고 묶음(Ad Pod)** 지원이 핵심. 이후 매월 날짜 릴리스(`2.6-YYYYMM`)로
  GPP·DOOH·refresh·durfloor 등을 계속 추가 중. **이 자료의 기준선.**
- **3.0 (2018 확정)** — 구조를 계층형으로 재설계했으나, 하위호환이 깨져 **실무 채택은 미미.**
  업계는 여전히 2.x를 씀.

> 즉, "OpenRTB를 공부한다"는 것은 현실적으로 **2.6을 공부한다**는 의미에 가깝습니다.

---

## 7. 다음으로 / Next

- 등장인물과 돈의 흐름이 궁금하면 → **[01 — RTB 생태계와 등장인물](01-rtb-ecosystem.md)**
- 입찰이 실제로 어떻게 흘러가는지 보고 싶으면 → **[02 — 한 번의 입찰, 100ms의 여정](02-bid-flow.md)**
- 모르는 약어가 나오면 언제든 → **[03 — 핵심 용어 사전](03-glossary.md)**
