# Stage 1 — Level 1 입문 자료

## Why
OpenRTB를 처음 접하는 독자가 "RTB가 무엇이고 왜 필요한가"의 큰 그림을 먼저 잡도록,
스펙 디테일 이전의 개념·등장인물·흐름을 입문 수준으로 제공한다.

## What
`material/level-1-foundations/` 에 4개 문서 작성:
- `00-overview.md` — OpenRTB 정의, Programmatic/RTB/OpenRTB 구분, 두 메시지(BidRequest/Response), 버전 개관
- `01-rtb-ecosystem.md` — DSP·SSP·Exchange·DMP·Ad Server·Publisher 역할과 돈/데이터 흐름
- `02-bid-flow.md` — 페이지 로드→노출→통지까지 100ms end-to-end 시퀀스(단계별)
- `03-glossary.md` — 한/영 용어 사전(등장인물·거래·가격·포맷·식별자·프라이버시·스펙)

## How
- 모든 설명은 한국어, 스펙 용어는 영문 병기.
- Mermaid 다이어그램으로 생태계/시퀀스/타임버짓 시각화.
- 각 문서 말미에 "다음으로" 내비게이션으로 단계 상승 경로 제공.
- 사실관계는 사전 조사(IAB Tech Lab 원문 대조)에 기반.

## Code locations
- `material/level-1-foundations/00-overview.md`
- `material/level-1-foundations/01-rtb-ecosystem.md`
- `material/level-1-foundations/02-bid-flow.md`
- `material/level-1-foundations/03-glossary.md`

## Retrospective
입문 단계에서 "낙찰 ≠ 과금" 같은 핵심 오해를 미리 심어두면 Level 2 통지 학습이 수월해진다.
용어집을 1단계에 두어 이후 모든 문서에서 역참조 가능하게 한 것이 효과적.
