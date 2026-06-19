# Level 1 · 03 — 핵심 용어 사전 / Glossary

> **이 문서에서 다루는 것**
> OpenRTB와 프로그래매틱 광고에서 반복적으로 등장하는 약어·용어를 한/영으로 정리합니다.
> 읽다가 막히는 단어가 나오면 여기로 돌아오세요. (해당하는 상세 문서 링크 포함)

---

## 등장인물 / Players & platforms

| 용어 | 영문 | 뜻 |
|---|---|---|
| 광고주 | Advertiser | 광고를 내보내고 비용을 내는 주체(브랜드/대행사) |
| 매체, 퍼블리셔 | Publisher | 광고 자리를 가진 앱·웹사이트·CTV 등 |
| 수요 측 플랫폼 | DSP (Demand-Side Platform) | 광고주 대신 임프레션을 **사는** 시스템 |
| 공급 측 플랫폼 | SSP (Supply-Side Platform) | 매체 대신 인벤토리를 **파는** 시스템 |
| 광고 거래소 | Ad Exchange | 경매가 열리는 장터. 실무에선 SSP와 통칭되기도 함 |
| 데이터 관리 플랫폼 | DMP (Data Management Platform) | 사용자를 세그먼트로 분류·공급하는 데이터 창고 |
| 애드 서버 | Ad Server | 광고 소재를 저장·노출하고 집계하는 시스템 |
| 표준 관리 기구 | IAB Tech Lab | OpenRTB 스펙을 관리하는 업계 기술 표준 기구 |

---

## 거래 개념 / Trading concepts

| 용어 | 영문 | 뜻 |
|---|---|---|
| 프로그래매틱 | Programmatic | 소프트웨어로 광고를 자동 거래하는 방식 전반 |
| 실시간 입찰 | RTB (Real-Time Bidding) | 노출 한 건씩 실시간 경매로 거래하는 방식 |
| 임프레션 | Impression (imp) | 광고 1회 노출(기회). 경매의 거래 단위 |
| 인벤토리 | Inventory | 매체가 가진 광고 자리(지면)의 총칭 |
| 입찰 요청 | BidRequest | SSP/Exchange → DSP로 가는 "살래?" 메시지 → [L2-02](../level-2-implementation/02-bidrequest-anatomy.md) |
| 입찰 응답 | BidResponse | DSP → SSP/Exchange로 가는 "산다" 메시지 → [L2-04](../level-2-implementation/04-bidresponse-and-auction.md) |
| 헤더비딩 | Header Bidding | 여러 SSP/거래소에 동시에 인벤토리를 내놓아 경쟁시키는 기법 |
| 비공개 거래 | PMP (Private Marketplace) | 초대된 구매자만 참여하는 비공개 경매 → [L3-01](../level-3-advanced/01-auction-pricing-deep.md) |
| 딜 | Deal | 특정 구매자와 사전 합의된 거래 조건(가격/우선권). `Deal` 객체 |

---

## 가격·경매 / Pricing & auction

| 용어 | 영문 | 뜻 |
|---|---|---|
| CPM | Cost Per Mille | 1,000회 노출당 비용. OpenRTB의 `price`는 CPM 기준 |
| 최저 입찰가 | Floor / `bidfloor` | 이 가격 미만 입찰은 무효인 하한선 |
| 정산가 | Clearing price | 승자가 실제로 지불하는 최종 가격 |
| 1차가 경매 | First-price auction (`at=1`) | 최고가 입찰자가 **자기가 부른 값**을 냄 |
| 2차가 경매 | Second-price auction (`at=2`) | 최고가 입찰자가 **2등가+α**를 냄 |
| 응답 제한시간 | `tmax` | 이 시간(ms) 내 미응답 시 입찰 무효 |
| 낙찰 통지 | Win notice (`nurl`) | 경매를 이겼음을 알리는 콜백 URL |
| 과금 통지 | Billing notice (`burl`) | 노출 확정(과금 가능) 시 호출되는 URL |
| 패찰 통지 | Loss notice (`lurl`) | 졌음 + 패찰 이유를 알리는 URL |
| 무입찰 사유 | NBR (No-Bid Reason) | DSP가 입찰하지 않은 이유 코드 → [L3-06](../level-3-advanced/06-edge-cases.md) |

---

## 광고 포맷 / Ad formats

| 용어 | 영문 | 뜻 |
|---|---|---|
| 배너 | Banner | 이미지/HTML 디스플레이 광고. `Banner` 객체 |
| 비디오 | Video | 인스트림/아웃스트림 동영상 광고. `Video` 객체 |
| 네이티브 | Native | 콘텐츠처럼 보이는 광고(제목·이미지·설명 조립). `Native` 객체 |
| 오디오 | Audio | 팟캐스트/스트리밍 오디오 광고. `Audio` 객체 |
| 커넥티드 TV | CTV (Connected TV) | 인터넷 연결 TV. 2.6의 핵심 대상 |
| 디지털 옥외광고 | DOOH (Digital Out-Of-Home) | 옥외 디지털 사이니지. `DOOH` 객체(2.6-202211) |
| 광고 묶음 | Ad Pod | CTV 광고 브레이크에 묶여 나가는 여러 광고 슬롯 → [L2-03](../level-2-implementation/03-impression-formats.md) |
| VAST | Video Ad Serving Template | 비디오 광고 소재를 기술하는 IAB XML 표준 |

---

## 식별자·데이터 / Identity & data

| 용어 | 영문 | 뜻 |
|---|---|---|
| 광고 식별자 | IFA (ID for Advertising) | 모바일 광고용 기기 ID (iOS IDFA / Android AAID) |
| 구매자 사용자 ID | `buyeruid` | 거래소가 특정 DSP를 위해 매핑한 사용자 ID |
| 확장 식별자 | EID (Extended IDs) | 제3자 ID 솔루션(UID2 등)을 싣는 `user.eids` → [L3-03](../level-3-advanced/03-identity.md) |
| 쿠키 싱크 | Cookie sync(ing) | DSP와 거래소가 같은 사용자를 서로의 ID로 매칭하는 과정 |
| 세그먼트 | Segment | "자동차 관심층" 같은 분류 단위. `Data`/`Segment` 객체 |

---

## 프라이버시·투명성 / Privacy & transparency

| 용어 | 영문 | 뜻 |
|---|---|---|
| GDPR | General Data Protection Regulation | EU 개인정보보호법. `Regs.gdpr` + `User.consent` (2.6 1급) |
| TCF | Transparency & Consent Framework | IAB의 GDPR 동의 처리 프레임워크. TC String을 사용 |
| 동의 문자열 | Consent string / TC string | 동의 상태를 인코딩한 문자열 |
| CCPA | California Consumer Privacy Act | 캘리포니아 프라이버시법. `Regs.us_privacy` (2.6 1급) |
| GPP | Global Privacy Platform | 여러 관할권 프라이버시 신호를 하나로 통합. `Regs.gpp`/`gpp_sid` → [L3-02](../level-3-advanced/02-privacy-regulatory.md) |
| COPPA | Children's Online Privacy Protection Act | 미국 아동 온라인 프라이버시법. `Regs.coppa` |
| DSA | Digital Services Act | EU 디지털서비스법. 광고 투명성. `Regs.ext.dsa` |
| 공급 경로 | Supply path | 임프레션이 매체→구매자에 도달하는 중개 경로 |
| 공급망 객체 | `schain` (SupplyChain) | 거쳐온 중개자들을 기록하는 객체 → [L3-04](../level-3-advanced/04-supply-chain.md) |
| 인증 판매자 | ads.txt / sellers.json | 누가 이 인벤토리를 팔 권한이 있는지 선언하는 보조 표준 |

---

## 스펙·버전 / Spec & versions

| 용어 | 영문 | 뜻 |
|---|---|---|
| 확장 필드 | `ext` | 스펙 표준 외 정보를 담는 확장 객체. 모든 주요 객체에 존재 |
| 도메인 객체 모델 | AdCOM (Advertising Common Object Model) | OpenRTB 3.0이 분리해낸 공용 객체 모델 → [L3-05](../level-3-advanced/05-openrtb3-adcom.md) |
| 광고 관리 API | Ad Management API | 소재 등록·관리를 위한 IAB API (3.0 계열) |
| 치환 매크로 | Substitution macro | `${AUCTION_PRICE}`처럼 런타임에 값으로 치환되는 자리표시자 |

---

## 다음으로 / Next

용어가 정리됐으면 본격적으로 메시지 내부로 들어갑니다.
→ **[Level 2-01 프로토콜 기본기](../level-2-implementation/01-protocol-basics.md)**
