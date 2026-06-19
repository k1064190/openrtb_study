# Level 3 · 03 — 아이덴티티와 식별자 / Identity & Identifiers

> **이 문서에서 다루는 것**
> RTB에서 "이 사용자가 누구인가"를 표현하는 식별자들 — 쿠키·`user.id`·`buyeruid`·`IFA`·`EID` — 와
> 쿠키 싱크, 그리고 서드파티 쿠키 종말 이후(post-cookie)의 흐름.
> **선수 지식**: [L2-02 §6 user](../level-2-implementation/02-bidrequest-anatomy.md#6-user--사용자), [02-프라이버시](02-privacy-regulatory.md).

---

## 1. 왜 식별자가 중요한가 / Why identity matters

식별자가 없으면 RTB의 핵심 기능 대부분이 무너집니다:

- **빈도 제한(frequency capping)**: 같은 사람에게 같은 광고를 N번 이상 안 보이기
- **타겟팅/리타겟팅**: 관심사·과거 행동 기반 입찰
- **어트리뷰션**: 노출/클릭이 전환으로 이어졌는지 측정
- **쿠키 매칭**: 거래소·DSP가 같은 사람을 서로의 ID로 연결

그래서 식별자는 "광고 가치"와 직결되지만, 동시에 **프라이버시 규제의 직접 대상**입니다([02](02-privacy-regulatory.md)).

---

## 2. 웹 식별자: user.id vs buyeruid / Web identifiers

웹에서는 전통적으로 쿠키 기반 식별자를 씁니다. OpenRTB에는 **두 개의 사용자 ID**가 있습니다.

| 필드 | 누구의 ID인가 | 설명 |
|---|---|---|
| `user.id` | **거래소(Exchange)** 측 ID | 거래소가 자기 쿠키/플랫폼에서 부여한 사용자 ID |
| `user.buyeruid` | **입찰자(Buyer/DSP)** 전용 ID | 거래소가 *이 특정 입찰자를 위해* 매핑해 둔 ID |

> 핵심: DSP는 `user.id`(거래소 ID)는 자기 시스템에선 의미가 없습니다. DSP가 자기 사용자 프로필을
> 찾으려면 **자기 ID 체계로 된 `buyeruid`** 가 필요합니다. 이 매핑을 만드는 과정이 **쿠키 싱크**입니다.

---

## 3. 쿠키 싱크 / Cookie syncing

거래소와 DSP가 "내 ID ↔ 네 ID" 대응표를 미리 만들어 두는 사전 작업입니다.
그래야 입찰 시점에 거래소가 `buyeruid`를 채워 보낼 수 있습니다.

```mermaid
sequenceDiagram
    participant U as 브라우저
    participant EX as Exchange (쿠키: EX-123)
    participant DSP as DSP (쿠키: DSP-abc)
    Note over U,DSP: (입찰과 별개로) 사전 쿠키 싱크
    U->>EX: 페이지에 거래소 픽셀 로드
    EX-->>U: redirect → DSP 싱크 URL (EX-123 전달)
    U->>DSP: DSP가 자기 쿠키 DSP-abc 읽음
    DSP->>DSP: 매핑 저장: EX-123 ⇄ DSP-abc
    Note over EX,DSP: 이후 입찰 시 buyeruid=DSP-abc 채워 전송
```

- 싱크는 **입찰 트래픽과 별개**로 미리/지속적으로 일어납니다.
- 매칭률(match rate)이 낮으면 `buyeruid`가 비어 와서 타겟팅이 약해집니다 — 운영 KPI 중 하나.
- ⚠️ 서드파티 쿠키 제약이 강화되면서 이 방식의 효력이 약해지고 있습니다(아래 §6).

---

## 4. 앱/CTV 식별자: IFA / Mobile & CTV

쿠키가 없는 앱·CTV 환경에서는 **기기 광고 식별자(IFA, ID for Advertising)** 를 씁니다.

| 필드 | 설명 |
|---|---|
| `device.ifa` | 광고용 기기 ID (iOS **IDFA**, Android **AAID**, CTV는 플랫폼별 ID) |
| `device.lmt` | `1`=Limit Ad Tracking. ⚠️ 식별자 기반 추적 **자제** 신호 |
| `device.dnt` | `1`=Do Not Track |

> ⚠️ **iOS ATT 충격**: 2021년 Apple의 App Tracking Transparency 도입 이후, 사용자가 명시 동의하지 않으면
> IDFA가 0으로 채워지거나 비게 됩니다. 그 결과 모바일 식별 가능 트래픽이 급감했고, 컨텍스트 타겟팅·
> 확률적 모델·대체 ID의 중요성이 커졌습니다.

---

## 5. 확장 식별자: EID / Extended IDs (`user.eids`)

서드파티 쿠키 의존을 줄이려는 **공용/대체 ID 솔루션**(UID2, ID5, RampID 등)을 표준 구조로 싣습니다.

```json
"user": {
  "eids": [
    {
      "source": "uidapi.com",                // ID 발급 출처(도메인)
      "uids": [
        { "id": "A1B2...hashed", "atype": 3 }  // 실제 ID 값 + 식별자 유형
      ]
    },
    {
      "source": "id5-sync.com",
      "uids": [ { "id": "ID5*xyz", "atype": 1 } ]
    }
  ]
}
```

| 필드 | 설명 |
|---|---|
| `eids[].source` | ID를 발급한 출처(보통 도메인) |
| `eids[].uids[]` | 그 출처가 부여한 ID 목록 |
| `uids[].id` | 실제 식별자 값(보통 해시/암호화) |
| `uids[].atype` | **Agent Type**: 식별자의 성격. 1=쿠키/기기 ID(브라우저 한정), 2=기기 IFA(앱 한정), 3=**사람 기반**(여러 기기 공유) |
| `uids[].ext` | 확장 |

**2.6-202409 추가 EID 속성**: `matcher`(매칭 주체), `inserter`(삽입 주체), `mm`(matching method) —
ID가 *어떻게* 채워졌는지의 출처/방식을 더 투명하게 표현합니다.

> **buyeruid vs eids**: `buyeruid`는 "이 거래소-이 DSP 쌍" 전용 단일 ID, `eids`는 "여러 당사자가 공유 가능한
> 표준 ID 묶음"입니다. 포스트쿠키 시대에는 `eids`(특히 사람 기반 `atype=3`)의 비중이 커집니다.

---

## 6. 쿠키 이후의 세계 / The post-cookie world

서드파티 쿠키 제약·IDFA 위축에 대응하는 흐름들:

```mermaid
graph TD
    POST[서드파티 쿠키/IDFA 약화] --> A[대체 ID<br/>UID2·ID5·RampID → user.eids]
    POST --> B[컨텍스트 타겟팅<br/>site/app/content 기반]
    POST --> C[Seller-Defined Audiences<br/>user.data/segment]
    POST --> D[Privacy Sandbox<br/>Topics·Protected Audience]
```

- **대체 ID**: 이메일/전화 해시 기반 사람 ID 등. `user.eids`로 운반.
- **컨텍스트 타겟팅**: 사용자가 아니라 **콘텐츠**(`site`/`app`/`content`/`cat`)에 맞춰 입찰 — 식별자 불필요.
- **Seller-Defined Audiences(SDA)**: 매체가 정의한 청중 세그먼트를 `user.data`/`segment`(+`segtax` 분류)로 전달.
- **Privacy Sandbox**(브라우저 차원): Topics(관심사), Protected Audience(구 FLEDGE, 온디바이스 경매) 등 —
  OpenRTB와 별개 메커니즘이지만 입찰 신호와 접목이 논의됩니다.

---

## 7. 한 장 요약 / Cheat sheet

| 환경 | 주 식별자 | OpenRTB 필드 |
|---|---|---|
| 웹 | 거래소 쿠키 ID / 구매자 ID | `user.id` / `user.buyeruid` |
| 앱·CTV | 기기 광고 ID | `device.ifa` (+ `lmt`/`dnt`) |
| 공용/대체 ID | UID2·ID5·RampID 등 | `user.eids[]` (`source`/`uids`/`atype`) |
| 청중 데이터 | 세그먼트 | `user.data[].segment[]` |

- `buyeruid`는 쿠키 싱크의 산물. 매칭률이 곧 타겟팅 품질.
- `lmt=1`/`coppa=1`/미동의 → 식별자 사용 자제.

---

## 8. 다음으로 / Next

식별자가 흐르는 **경로 자체의 신뢰**로 넘어갑니다 — 누가 이 인벤토리를 팔 자격이 있나?
→ **[04 — 공급망 투명성](04-supply-chain.md)**
