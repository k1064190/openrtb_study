# Stage 2 — Level 2 실무 자료

## Why
입문 개념을 잡은 독자가 **실제 BidRequest/BidResponse를 읽고 쓸 수 있도록**,
전송 규약과 핵심 스펙 객체·필드·실예시를 실무 수준으로 제공한다.

## What
`material/level-2-implementation/` 에 5개 문서 작성:
- `01-protocol-basics.md` — HTTP POST/JSON, `x-openrtb-version`, no-bid(204/`nbr`), `tmax`, 압축, `cur`, `secure`
- `02-bidrequest-anatomy.md` — BidRequest 객체 트리, 최상위/`imp`/`pmp`·`deal`/`site`·`app`·`dooh`/`device`·`geo`/`user`·`data`·`segment`/`source`/`regs` 필드표
- `03-impression-formats.md` — Banner+Format, Video(+Ad Pod), Native(문자열 request), Audio, 주요 열거값
- `04-bidresponse-and-auction.md` — BidResponse/SeatBid/Bid, `at`, nurl/burl/lurl 생애주기, 치환 매크로, 가격 암호화
- `05-worked-examples.md` — 배너/CTV pod/네이티브/무입찰 완결 JSON 예시(주석 포함)

## How
- 객체별 `필드/타입/필수/설명` 4열 표로 정리, 스펙 표기(required/recommended/optional) 준수.
- ⚠️ 표기로 현업 빈출 오해(낙찰≠과금, `at=3`은 Deal 레벨, native.request는 문자열 등) 강조.
- 실예시는 합성 데이터로 작성하되 구조는 스펙 정확성 유지.

## Code locations
- `material/level-2-implementation/01-protocol-basics.md`
- `material/level-2-implementation/02-bidrequest-anatomy.md`
- `material/level-2-implementation/03-impression-formats.md`
- `material/level-2-implementation/04-bidresponse-and-auction.md`
- `material/level-2-implementation/05-worked-examples.md`

## Retrospective
필드 표가 방대해 가독성이 관건이었다 — 미디어 객체를 별도 문서(03)로 분리해 02의 부피를 통제.
04에서 다룬 nurl/burl/lurl 생애주기 시퀀스가 L3 가격/정산 이해의 토대가 됨.
