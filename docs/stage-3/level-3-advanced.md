# Stage 3 — Level 3 심화 자료

## Why
실무 독자가 **스펙을 정복하고 현업 이슈를 이해**하도록, 경매·가격 전략, 프라이버시/규제,
아이덴티티, 공급망, 차세대 스펙, 엣지케이스를 심화 수준으로 제공한다.

## What
`material/level-3-advanced/` 에 6개 문서 작성:
- `01-auction-pricing-deep.md` — 1st/2nd price 정산, 1차가 전환 배경, bid shading, floor 종류(durfloor), 딜 3유형, 가격 암호화, 헤더비딩 구조
- `02-privacy-regulatory.md` — GDPR/TCF, CCPA/us_privacy(`"1YNN"`), GPP(섹션 ID 표), COPPA, EU DSA, 입찰 전 게이트
- `03-identity.md` — user.id/buyeruid, 쿠키 싱크, IFA/ATT, EID(eids·atype·matcher), 포스트쿠키 흐름
- `04-supply-chain.md` — schain/SupplyChainNode, ads.txt/app-ads.txt/sellers.json, 교차검증 흐름
- `05-openrtb3-adcom.md` — 버전 이력 표, 3.0 4계층, AdCOM, Ad Management API, 채택 한계
- `06-edge-cases.md` — NBR/Loss reason 코드표, test 플래그, 멀티 임프, 함정 모음, 베스트 프랙티스

## How
- 사전 조사 3종(버전 이력 / 프라이버시 신호 / 공급망·통지)의 검증 사실을 반영.
- 흔한 오해 교정: Loss Reason Codes는 OpenRTB 3.0(AdCOM 아님), `at=3`은 Deal 레벨, `100`/`102` 코드 의미 등.
- `ext`→1급 필드 승격 패턴, 입찰 전 프라이버시 게이트 플로우차트로 실무 직관 강화.

## Code locations
- `material/level-3-advanced/01-auction-pricing-deep.md`
- `material/level-3-advanced/02-privacy-regulatory.md`
- `material/level-3-advanced/03-identity.md`
- `material/level-3-advanced/04-supply-chain.md`
- `material/level-3-advanced/05-openrtb3-adcom.md`
- `material/level-3-advanced/06-edge-cases.md`

## Retrospective
조사 단계에서 원문(verbatim) 대조로 다수의 통념 오류를 잡아낸 것이 자료 신뢰도의 핵심이었다.
코드표(Loss/NBR)는 버전 변동이 있으므로 "원문 1차 출처 확인" 원칙을 반복 명시.
