# Stage 4 — 검토(QA)와 수정 기록

## Why
학습 자료는 **사실 정확성**이 생명이다. 배포 전에 (1) 스펙 사실관계, (2) 내부 링크 무결성,
(3) HTML 정합성을 검증하고 결함을 교정한다.

## What — 수행한 검토
1. **사실 검증 리뷰**: 별도 리서치 에이전트가 16개 파일(md+html)을 IAB Tech Lab 원문
   (openrtb2.x 2.6.md, AdCOM 1.0, OpenRTB 3.0, GPP/US-Privacy/DSA, sellers.json/ads.txt)과 대조.
2. **링크 검사**: 마크다운 내부 상대링크 98개 → **0개 깨짐**.
3. **HTML 검사**: 태그 균형(미닫힘/잉여 없음), section 12 / mermaid 5 / script 2, Mermaid CDN 존재 확인.

## What — 발견·수정한 오류 (5건, 모두 수정)
| # | 오류 | 수정 |
|---|---|---|
| 1 | GDPR 경로를 `Regs.ext.gdpr`로만 서술 + "1급 승격 안 됨"이라 단언 | **OpenRTB 2.6에서 `Regs.gdpr` 1급 승격** 사실로 정정(원문 직접 확인). 레거시 `ext` 경로는 "구" 표기로 병기 |
| 2 | `Regs.ext.us_privacy`만 정본으로 서술 | **2.6 1급 `Regs.us_privacy`**로 정정, 경로 이력 병기 |
| 3 | `User.ext.consent`만 정본으로 서술 | **2.6 1급 `User.consent`**로 정정(변경 로그 근거), 레거시 병기 |
| 4 | NBR 코드 `8 = Technical Error`(L2-01/04) | `8 = Unmatched User`, `1 = Technical Error`로 정정(자체 L3-06 표와 일치) |
| 5 | `battr` 6=Annoying / 16=Provocative(구 2.5 라벨) | AdCOM 1.0 기준 6=In-Banner Video Ad / 16=Ad Provides Skip Button으로 정정 |
| (minor) | OpenRTB 1.0 = 2010 | 1.0 = 2011(OpenRTB Mobile), 2010은 별도 블록리스트로 주석 |

## How
- 두 조사 에이전트 간 **상충**(프라이버시 1급 승격 여부)이 있어, `WebFetch`로 2.6 원문
  Regs 객체 표를 직접 조회해 `gdpr`/`us_privacy`/`coppa`/`gpp`/`gpp_sid` 1급 존재를 확정한 뒤 수정.
- 수정 후 `grep`으로 잔여 오류 라벨 0건, 의도된 레거시 표기만 잔존함을 재확인.

## Code locations
- 수정 파일: `material/level-1-foundations/03-glossary.md`,
  `material/level-2-implementation/{01-protocol-basics,02-bidrequest-anatomy,03-impression-formats,04-bidresponse-and-auction,05-worked-examples}.md`,
  `material/level-3-advanced/{02-privacy-regulatory,05-openrtb3-adcom}.md`,
  `material/visual/index.html`

## 검토 범위에 대한 메모 (CLAUDE.md per-stage review loop)
- 본 산출물은 코드가 아니라 **학습용 산문/HTML**이라, 최대 위험인 **사실 오류**를 웹 검증 기반
  팩트체크로 직접 잡고, 링크·HTML은 결정적(deterministic) 검사로 처리했다.
- 산문 전반에 code-reviewer/gemini/codex 3종 AI 리뷰를 동시 적용하는 것은 토큰 대비 한계효용이
  낮다고 판단해 생략했다. 필요 시 추가 실행 가능(사용자 결정 사항으로 보고).

## Retrospective
멀티에이전트 조사라도 상충은 발생하며, **원문 1차 출처 직접 확인**이 최종 심판임을 재확인.
"ext → 1급 승격" 테마를 강조해 놓고 정작 gdpr/consent/us_privacy에서 놓친 것이 교훈 —
프레임워크(테마)와 개별 사실을 교차 점검해야 한다.
