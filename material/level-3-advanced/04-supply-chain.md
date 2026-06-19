# Level 3 · 04 — 공급망 투명성 / Supply Chain Transparency

> **이 문서에서 다루는 것**
> 임프레션이 매체 → 구매자에 도달하기까지 거친 중개자들을 기록·검증하는 체계 —
> `schain`(SupplyChain) 객체, 그리고 `ads.txt`/`app-ads.txt`/`sellers.json`이 맞물려 사기를 막는 원리.
> **선수 지식**: [L2-02 §7 source](../level-2-implementation/02-bidrequest-anatomy.md#7-source--거래-출처와-공급망).

---

## 1. 왜 필요한가 / The problem

프로그래매틱은 중개자가 많아 경로가 불투명합니다. 이를 악용한 대표적 사기:

- **도메인 스푸핑(domain spoofing)**: 싸구려 사이트가 "나 nytimes.com이야"라고 거짓 신고해 비싸게 팖.
- **무단 재판매(unauthorized reselling)**: 매체가 허락한 적 없는 중개자가 멋대로 인벤토리를 되팖.

구매자는 "내가 산 이 임프레션이 **진짜 그 매체**의 것이고, **정당한 경로**로 왔나?"를 검증할 방법이 필요합니다.
이를 위해 IAB Tech Lab이 만든 4종 세트가 맞물려 돌아갑니다.

```mermaid
graph LR
    ADS["ads.txt / app-ads.txt<br/>(매체가 선언: 누가 팔 권한 있나)"] --- SELLERS["sellers.json<br/>(거래소가 선언: 이 계정ID는 누구 것)"]
    SELLERS --- SCHAIN["schain<br/>(요청에 기록: 실제로 거친 노드들)"]
    SCHAIN --- BUYER["구매자: 세 개를 교차검증"]
```

---

## 2. SupplyChain 객체 (`schain`)

요청이 거쳐온 모든 중개 노드를 **순서대로** 기록합니다. `BidRequest.source.schain`에 위치.

| 필드 | 타입 | 필수 | 설명 |
|---|---|---|---|
| `complete` | int | **required** | 체인이 인벤토리 소유자까지 **빠짐없이** 이어지는가. `1`=완전, `0`=불완전 |
| `nodes` | object[] | **required** | SupplyChainNode 배열. **순서가 의미를 가짐** |
| `ver` | string | **required** | 스펙 버전(예: `"1.0"`) |
| `ext` | object | optional | 확장 |

> **노드 순서**: `nodes[0]` = 인벤토리 소유자(매체의 첫 SSP/거래소), **마지막 노드 = 이 요청을 보낸 주체**.
> `complete=0`이면 상류 어딘가가 누락/불명 — **의심 신호**입니다.

### 2.1 SupplyChainNode

| 필드 | 타입 | 필수 | 설명 |
|---|---|---|---|
| `asi` | string | **required** | 입찰자가 접속하는 광고 시스템의 **정규 도메인**(SSP/Exchange 등) |
| `sid` | string | **required** | 그 시스템 안에서의 **판매자/리셀러 계정 ID**(≤64자). 해당 시스템 `sellers.json`의 `seller_id`와 일치해야 함 |
| `hp` | int | **required** | 이 노드가 **결제 흐름**에 관여하는가. `1`이면 `asi`가 `sid`에게 대금을 지급 |
| `rid` | string | optional | 이 판매자가 발급한 요청 ID |
| `name` | string | optional | `sid` 계정으로 정산받는 법인명 |
| `domain` | string | optional | 이 노드 주체의 사업 도메인 |
| `ext` | object | optional | 확장 |

### 2.2 예시

```json
"source": {
  "schain": {
    "complete": 1,
    "ver": "1.0",
    "nodes": [
      { "asi": "ssp-a.example", "sid": "publisher-007", "hp": 1 },
      { "asi": "exchange-b.example", "sid": "reseller-42", "hp": 1 }
    ]
  }
}
```

> 읽는 법: 매체가 `ssp-a.example`의 계정 `publisher-007`로 시작 → `exchange-b.example`의 `reseller-42`가
> 되팔아 현재 요청에 도달. `complete=1`이라 중간 누락 없음.

> **버전 이력**: 2.5에서는 `Source.ext.schain`(확장)이었다가 **2.6에서 1급 필드 `Source.schain`** 으로 승격.

---

## 3. 동반 표준 / Companion specs

### 3.1 ads.txt (Authorized Digital Sellers)

매체가 자기 도메인 루트(`/ads.txt`)에 "누가 내 인벤토리를 팔 권한이 있나"를 공개 선언.
각 줄: `<광고시스템 도메인>, <매체의 판매자 계정 ID>, <DIRECT|RESELLER>, <인증기관 ID(선택)>`

```text
# news.example/ads.txt
ssp-a.example, publisher-007, DIRECT, f08c47fec0942fa0
exchange-b.example, reseller-42, RESELLER, a1b2c3d4e5
```

- **DIRECT**: 매체가 그 계정을 직접 통제.
- **RESELLER**: 매체가 허락한 제3자가 대신 판매.
- 답하는 질문: **"어떤 시스템의 어떤 계정 ID가 이 도메인을 팔아도 되나?"**

### 3.2 app-ads.txt

앱(모바일/CTV/OTT)용 확장. 문법은 동일하되, 앱은 웹 루트가 없으므로 **앱스토어에 등록된 개발자 웹사이트
URL**(`app.storeurl`로 유추)에서 `/app-ads.txt`를 크롤링합니다.

### 3.3 sellers.json

각 광고 시스템(SSP/거래소)이 `/sellers.json`에 "내 각 `seller_id`가 **실제로 누구 것**인지"를 공개.
각 항목: `seller_id`, `name`, `domain`, `seller_type`(`PUBLISHER`/`INTERMEDIARY`/`BOTH`).

```json
{
  "sellers": [
    { "seller_id": "publisher-007", "name": "News Example Inc", "domain": "news.example", "seller_type": "PUBLISHER" },
    { "seller_id": "reseller-42", "name": "Reseller Co", "domain": "reseller.example", "seller_type": "INTERMEDIARY" }
  ]
}
```

- 답하는 질문: **"이 거래소의 계정 X는 도대체 누구인가?"**

---

## 4. 검증 흐름 / How a buyer verifies

`schain`의 각 노드를 두 선언과 교차검증하면 경로의 진위가 드러납니다.

```mermaid
flowchart TD
    START[schain의 각 노드 asi+sid] --> S1[asi 시스템의 sellers.json 조회]
    S1 --> S2{sid가 sellers.json에 있나?<br/>name/domain/type 확인}
    S2 -- 없음 --> FRAUD[🚩 무단 판매 의심]
    S2 -- 있음 --> A1[매체의 ads.txt/app-ads.txt 조회]
    A1 --> A2{asi+sid가 DIRECT/RESELLER로<br/>인가돼 있나?}
    A2 -- 없음 --> FRAUD
    A2 -- 인가됨 --> NEXT{모든 노드 통과 & complete=1?}
    NEXT -- 예 --> TRUST[✅ 경로 신뢰]
    NEXT -- 아니오 --> SUSPECT[⚠️ 불완전/불일치 → 가치 할인 또는 차단]
```

정리하면:
1. **schain**은 *실제 거친 경로*(asi+sid 노드들)를 기록한다.
2. 각 노드의 `asi` 시스템 **sellers.json**으로 `sid`의 정체(name/domain/type)를 확인한다.
3. 매체의 **ads.txt/app-ads.txt**가 그 `asi`+`sid` 조합을 DIRECT/RESELLER로 인가했는지 확인한다.
4. 모든 노드가 인가되고 `complete=1`이면 신뢰. 하나라도 어긋나면 스푸핑/무단판매로 본다.

> IAB Tech Lab은 ads.txt/app-ads.txt와 참조된 sellers.json을 주기적으로 자동 교차검사합니다.

---

## 5. 운영 함의 / Why it matters operationally

- **서버사이드 헤더비딩**([L3-01 §7](01-auction-pricing-deep.md))처럼 경로가 길어질수록 `schain` 노드가 늘고,
  투명성 검증의 가치가 커집니다.
- 구매자는 보통 "완전한 schain + ads.txt 인가된 경로"에만 입찰하거나, 그렇지 않은 경로의 입찰가를 할인합니다.
- `hp`(payment flow)는 **돈이 실제로 흐르는 노드**를 표시해, 마진 누수·유령 중개자(reseller) 탐지에 쓰입니다.

---

## 6. 한 장 요약 / Cheat sheet

| 표준 | 누가 게시 | 위치 | 답하는 질문 |
|---|---|---|---|
| **ads.txt** | 매체(웹) | `domain/ads.txt` | 누가 이 도메인을 팔 권한이 있나? |
| **app-ads.txt** | 매체(앱) | 개발자 사이트 `/app-ads.txt` | 누가 이 앱을 팔 권한이 있나? |
| **sellers.json** | 광고 시스템 | `system/sellers.json` | 이 계정 ID는 누구 것인가? |
| **schain** | 요청에 동봉 | `source.schain` | 실제로 어떤 노드를 거쳤나? |

핵심 필드: `complete`(완전성), 노드의 `asi`+`sid`+`hp`.

---

## 7. 다음으로 / Next

2.x 세계를 다 봤습니다. 이제 차세대 설계인 **OpenRTB 3.0과 AdCOM**을 봅니다.
→ **[05 — OpenRTB 3.0과 AdCOM](05-openrtb3-adcom.md)**
