# OpenRTB 학습 자료 / OpenRTB Study Kit

프로그래매틱 광고의 핵심 프로토콜인 **OpenRTB(Open Real-Time Bidding)** 를
입문부터 스펙 레벨까지 단계적으로 정복하기 위한 한국어 학습 자료입니다.
설명은 한국어로, **스펙 필드명·예시는 영문 원문**으로 병기합니다.

> **기준 버전 / Baseline**
> 이 자료는 현재 실무에서 지배적으로 쓰이는 **OpenRTB 2.x 라인(2.6 기준)** 을
> 중심으로 작성했고, **OpenRTB 3.0 / AdCOM** 은 Level 3에서 별도로 다룹니다.
> 모든 필드명·매크로·코드값은 IAB Tech Lab 원문 스펙과 대조했습니다.
> (조사 기준 시점: 2026년 6월)

---

## 이 자료를 읽는 법 / How to use

3개의 레벨이 **입문 → 실무 → 심화** 순서로 누적되도록 설계되어 있습니다.
처음 보신다면 Level 1을 순서대로 읽고, 한 레벨을 끝낼 때마다 다음 레벨로 올라가세요.

- **Level 1 (입문 / Foundations)** — "RTB가 도대체 뭐고 왜 필요한가"
  광고 생태계, 등장인물, 입찰이 일어나는 100ms의 흐름을 큰 그림으로.
- **Level 2 (실무 / Implementation)** — "실제 요청/응답을 읽고 쓸 수 있다"
  전송 규약과 핵심 스펙 객체(BidRequest/BidResponse), 광고 포맷, 경매 처리, 실제 JSON 예시.
- **Level 3 (심화 / Advanced)** — "스펙을 정복하고 현업 이슈를 이해한다"
  경매·가격 심화, 프라이버시/규제(GDPR·CCPA·GPP·DSA), 공급망 투명성, 아이덴티티,
  OpenRTB 3.0/AdCOM, 그리고 엣지케이스.

함께 제공되는 **`material/visual/index.html`** 는 위 내용을 한 페이지에서
다이어그램·접이식 섹션으로 훑어볼 수 있는 인터랙티브 시각 자료입니다.
빠르게 복습하거나 전체 그림을 다시 잡을 때 사용하세요.

---

## 목차 / Table of Contents

### Level 1 — 입문 (Foundations)
| # | 문서 | 한 줄 요약 |
|---|---|---|
| 0 | [개요와 학습 경로](material/level-1-foundations/00-overview.md) | OpenRTB란 무엇이고 왜 존재하는가, RTB·프로그래매틱 개념 |
| 1 | [RTB 생태계와 등장인물](material/level-1-foundations/01-rtb-ecosystem.md) | Advertiser·DSP·Ad Exchange·SSP·Publisher와 돈/데이터의 흐름 |
| 2 | [한 번의 입찰, 100ms의 여정](material/level-1-foundations/02-bid-flow.md) | 페이지 로드부터 광고 노출까지 end-to-end 시퀀스 |
| 3 | [핵심 용어 사전](material/level-1-foundations/03-glossary.md) | 자주 나오는 약어·용어 한/영 정리 |

### Level 2 — 실무 (Implementation)
| # | 문서 | 한 줄 요약 |
|---|---|---|
| 1 | [프로토콜 기본기](material/level-2-implementation/01-protocol-basics.md) | 전송 방식(HTTP/JSON), no-bid, tmax, 버전 헤더, 압축 |
| 2 | [BidRequest 해부](material/level-2-implementation/02-bidrequest-anatomy.md) | BidRequest·Imp·Site/App·Device·User·Source·Regs 객체 트리 |
| 3 | [광고 포맷: 배너·비디오·네이티브·오디오](material/level-2-implementation/03-impression-formats.md) | Banner/Format, Video(+Ad Pod), Native, Audio |
| 4 | [BidResponse와 경매 처리](material/level-2-implementation/04-bidresponse-and-auction.md) | BidResponse·SeatBid·Bid, 경매 타입, 낙찰/패찰 통지, 매크로 |
| 5 | [실전 JSON 예시 모음](material/level-2-implementation/05-worked-examples.md) | 배너/비디오/네이티브 요청·응답 전체 예시(주석 포함) |

### Level 3 — 심화 (Advanced)
| # | 문서 | 한 줄 요약 |
|---|---|---|
| 1 | [경매·가격 심화](material/level-3-advanced/01-auction-pricing-deep.md) | 1st/2nd price, 헤더비딩, floor 종류, durfloor, 가격 암호화 |
| 2 | [프라이버시와 규제](material/level-3-advanced/02-privacy-regulatory.md) | GDPR/TCF, CCPA/us_privacy, GPP, COPPA, EU DSA |
| 3 | [아이덴티티와 식별자](material/level-3-advanced/03-identity.md) | cookie·buyeruid·IFA·EID, 쿠키 싱크, 포스트쿠키 |
| 4 | [공급망 투명성](material/level-3-advanced/04-supply-chain.md) | schain, sellers.json, ads.txt/app-ads.txt, 사기 방지 |
| 5 | [OpenRTB 3.0과 AdCOM](material/level-3-advanced/05-openrtb3-adcom.md) | 계층형 아키텍처, AdCOM, Ad Management API, 채택 현황 |
| 6 | [엣지케이스와 베스트 프랙티스](material/level-3-advanced/06-edge-cases.md) | no-bid 코드, loss reason, 테스트 플래그, CTV pod, 흔한 함정 |

---

## 권위 있는 출처 / Authoritative sources

이 자료의 사실관계는 아래 IAB Tech Lab 원문을 기준으로 합니다.
세부 논의가 필요하면 항상 아래 원문을 1차 출처로 보세요.

- **OpenRTB 2.x (2.6+) 정본**: https://github.com/InteractiveAdvertisingBureau/openrtb2.x
- **OpenRTB 2.6 스펙(Markdown)**: https://github.com/InteractiveAdvertisingBureau/openrtb2.x/blob/main/2.6.md
- **OpenRTB 3.0 FINAL**: https://github.com/InteractiveAdvertisingBureau/openrtb
- **AdCOM 1.0 (도메인 객체 모델)**: https://github.com/InteractiveAdvertisingBureau/AdCOM
- **SupplyChain(schain) 객체**: https://github.com/InteractiveAdvertisingBureau/openrtb/blob/main/supplychainobject.md
- **GPP(Global Privacy Platform)**: https://github.com/InteractiveAdvertisingBureau/Global-Privacy-Platform
- **ads.txt / sellers.json**: https://iabtechlab.com/ads-txt/ · https://iabtechlab.com/sellers-json/

> 라이선스: OpenRTB와 AdCOM 스펙은 **Creative Commons Attribution 3.0 (CC BY 3.0)** 으로 공개되어 있습니다.

---

## 표기 규약 / Conventions

- 스펙 필드·객체·코드값은 `monospace` 로 표기합니다. 예: `BidRequest.imp[].bidfloor`
- 필드 표는 `필드 / 타입 / 필수 / 설명` 4열을 기본으로 합니다.
  필수도(Requirement)는 스펙 표기를 따릅니다: **required**(필수) · **recommended**(권장) · **optional**(선택).
- 다이어그램은 GitHub에서 바로 렌더링되는 **Mermaid** 로 그렸습니다.
- ⚠️ 표시는 현업에서 자주 틀리는 지점이나 스펙상 주의점입니다.
