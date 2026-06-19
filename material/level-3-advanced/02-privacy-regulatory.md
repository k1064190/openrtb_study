# Level 3 · 02 — 프라이버시와 규제 / Privacy & Regulatory Signals

> **이 문서에서 다루는 것**
> OpenRTB가 GDPR·CCPA·GPP·COPPA·EU DSA 같은 규제를 어떤 필드로 신호하는지,
> 정확한 JSON 경로·값 형식·예시와 함께 정리합니다. **입찰자는 이 신호를 보고 데이터 사용 범위를 정해야 합니다.**
> **선수 지식**: [L2-02 §8 regs](../level-2-implementation/02-bidrequest-anatomy.md#8-regs--규제-신호).

> **`ext` → 1급 필드 승격 패턴**: 새 규제 신호는 보통 `Regs.ext.*`로 등장했다가 안정화되면 `Regs.*`로 승격됩니다.
> 전환기에는 **두 경로가 모두** 나타나므로, 입찰자는 둘 다 읽을 수 있어야 합니다.

---

## 1. 신호 지도 / The map of signals

```mermaid
graph TD
    REGS[regs] --> COPPA["coppa (1급)"]
    REGS --> GPP["gpp / gpp_sid (1급, 2.6-202211)"]
    REGS --> GDPR["gdpr (1급, 2.6)"]
    REGS --> USP["us_privacy (1급, 2.6)"]
    REGS --> EDSA["ext.dsa (객체)"]
    USER[user] --> CONSENT["consent (1급 2.6, TCF TC String)"]
```

| 규제 | 어디서? | 핵심 필드 |
|---|---|---|
| GDPR (EU) | `regs` + `user` | `regs.gdpr`, `user.consent` |
| CCPA / US Privacy | `regs` | `regs.us_privacy` |
| GPP (통합) | `regs` | `regs.gpp`, `regs.gpp_sid` |
| COPPA (US 아동) | `regs` | `regs.coppa` |
| EU DSA | `regs` + `bid` | `regs.ext.dsa`, `bid.ext.dsa` |

---

## 2. GDPR + TCF

GDPR은 **두 필드의 조합**으로 신호됩니다: "GDPR이 적용되나?"(flag) + "사용자가 동의했나?"(consent string).

| 신호 | JSON 경로 | 타입 | 값 |
|---|---|---|---|
| GDPR 적용 여부 | `Regs.gdpr` (구 `Regs.ext.gdpr`) | int | `0`=아니오, `1`=예, 생략=불명 |
| 동의 문자열(TC String) | `User.consent` (구 `User.ext.consent`) | string | TCF v2 TC String (web-safe base64) |

```json
{
  "regs": { "gdpr": 1 },
  "user": { "consent": "CPXxRfAPXxRfAAfKABENB-CgAAAAAAAAAAYgAAAAAAAA" }
}
```

> ⚠️ **GDPR=1인데 consent string이 없으면**: IAB 권고상 "모든 목적·모든 당사자에 대해 **거부(opt-out)**"로
> 해석해야 합니다. 즉, "동의 없음"은 "마음대로 써도 됨"이 아니라 "쓰면 안 됨"입니다.

**TC String이 인코딩하는 것(개략)**: 버전·생성/갱신 시각, CMP ID/버전, 동의 언어, Global Vendor List 버전,
**목적별 동의(Purposes Consent)**, **벤더별 동의(Vendor Consents)**, 정당한 이익(Legitimate Interest),
퍼블리셔 국가·제한 등. 입찰자(벤더)는 자신의 벤더 ID와 필요한 목적이 동의됐는지 확인하고 행동해야 합니다.

> **버전 주의**: OpenRTB **2.6**에서 `gdpr`·`consent`가 1급 필드(`Regs.gdpr` / `User.consent`)로 승격됐습니다
> (`coppa`·`gpp`와 동일한 패턴). `Regs.ext.gdpr` / `User.ext.consent`는 2.5 이하의 레거시 경로로,
> 전환기에는 두 경로가 모두 나타나니 입찰자는 양쪽을 다 읽을 수 있어야 합니다.

---

## 3. CCPA / US Privacy String

| 신호 | JSON 경로 | 타입 |
|---|---|---|
| US Privacy 문자열 | `Regs.us_privacy` (2.6 1급, 구 `Regs.ext.us_privacy` 2.2+) | string |

형식: **정확히 4글자.** 각 자리가 하나의 의미를 가집니다(2~4번째는 `Y`/`N`/`-`).

`"1YNN"` 해독:

| 자리 | 글자 | 의미 | 값 |
|---|---|---|---|
| 1 | `1` | 스펙 버전 | Version 1 |
| 2 | `Y` | **고지/옵트아웃 기회 제공** 여부 | 제공함(Yes) |
| 3 | `N` | **판매 옵트아웃**을 사용자가 신호했는가 | 아니오(옵트아웃 안 함) |
| 4 | `N` | LSPA(IAB 제한 서비스 제공자 협약) 적용 | 아니오 |

```json
{ "regs": { "us_privacy": "1YNN" } }
```

> ⚠️ 2~3번째 자리 해석을 헷갈리는 2차 자료가 많습니다. 정설: **2=고지 제공, 3=판매 옵트아웃, 4=LSPA.**
> 그래서 `1YNN` = "v1, 고지함, 사용자는 옵트아웃 안 함, LSPA 비적용".
> (경로 이력: 2.6 1급 `Regs.us_privacy` ← 2.2+ `Regs.ext.us_privacy` ← 2.0–2.1 `User.ext.us_privacy`.)

---

## 4. GPP — Global Privacy Platform

여러 관할권의 프라이버시 신호를 **하나의 컨테이너**로 통합·전송하려는 IAB 표준.
TCF-only(`gdpr`+`consent`)와 us_privacy를 **대체**하는 방향입니다.

| 신호 | JSON 경로 | 타입 | 의미 |
|---|---|---|---|
| GPP 문자열 | `Regs.gpp` | string | GPP 통합 동의 문자열 |
| 적용 섹션 ID | `Regs.gpp_sid` | int[] | 이 거래에 적용되는 섹션 ID(들). 보통 1개 |

- **1급 필드**(`Regs.gpp`/`Regs.gpp_sid`)로 **OpenRTB 2.6-202211**에서 추가. 그 전엔 `Regs.ext.gpp`/`Regs.ext.gpp_sid`.
- `gpp_sid`는 "GPP 문자열 안의 *어느 섹션*이 이 거래를 지배하는지" 지정. 구조용 섹션(Header=3, Signal Integrity=4)은 제외.

```json
{
  "regs": {
    "gpp": "DBABzw~1YNN~BVQqAAAAAA.QA",
    "gpp_sid": [7, 8]
  }
}
```

### 4.1 GPP 문자열 구조

- 여러 섹션을 **`~`(틸데)**로 이어 붙임: `[Header]~[Section]~[Section]…`
- **Header**(필수 첫 섹션): 타입(고정 `3`), GPP 버전(현재 `1`), **포함된 섹션 ID 목록과 순서**를 인코딩.
- **식별자**: GPP 문자열의 인코딩된 헤더는 글자 **`D`** 로 시작합니다(맨몸 TCF TC String은 `C`로 시작) → 구분 가능.

### 4.2 주요 섹션 ID

| ID | 약칭 | 섹션 |
|---|---|---|
| 2 | tcfeuv2 | EU TCF v2 |
| 3 | — | GPP Header (구조용) |
| 5 | tcfcav1 | Canadian TCF |
| 6 | uspv1 | US Privacy (구 us_privacy) |
| 7 | **usnat** | US National (MSPA) |
| 8 | **usca** | California |
| 9~ | usva, usco, usct, ... | 버지니아·콜로라도·코네티컷 등 주별 신호 |

> 미국 주별 섹션(7~)은 IAB의 "US State Signals"/MSPA 프레임워크로, 단일 `us_privacy`(CCPA)를
> **주별 세분화 섹션**으로 대체합니다.

---

## 5. COPPA

| 신호 | JSON 경로 | 타입 | 값 |
|---|---|---|---|
| COPPA 대상 | `Regs.coppa` | int | `0`=아니오, `1`=예 |

```json
{ "regs": { "coppa": 1 } }
```

- 가장 오래된 신호 중 하나로 **1급 필드**(OpenRTB 2.2부터). 미국 FTC의 아동(13세 미만) 보호.
- `coppa=1`이면 입찰자는 **개인 식별자·행태 타겟팅을 쓰지 않아야** 합니다.

---

## 6. EU DSA (Digital Services Act)

EU 디지털서비스법 **제26조** 광고 투명성 의무 대응. 요청엔 `Regs.ext.dsa`, 응답엔 `Bid.ext.dsa`.
(2024년 1월 IAB Tech Lab **커뮤니티 확장**으로 공개, 현재 `ext`에 위치.)

### 요청 — `Regs.ext.dsa`

| 필드 | 타입 | 값 |
|---|---|---|
| `dsarequired` | int | `0`=불필요, `1`=지원(있/없 모두 허용), `2`=필수(없으면 응답 거부), `3`=필수+퍼블리셔가 온라인 플랫폼 |
| `pubrender` | int | `0`=퍼블리셔 렌더 불가, `1`=`adrender`에 따라 가능, `2`=퍼블리셔가 렌더 |
| `datatopub` | int | `0`=투명성 데이터 보내지 마, `1`=선택, `2`=보내라 |
| `transparency` | object[] | 각: `domain`(파라미터 적용 주체), `dsaparams`(int[] 파라미터) |

### 응답 — `Bid.ext.dsa`

| 필드 | 타입 | 의미 |
|---|---|---|
| `behalf` | string | 누구를 **대신해** 광고가 노출되는가(≤100자) |
| `paid` | string | 누가 **광고비를 냈는가**(behalf와 같아도 항상 포함, ≤100자) |
| `transparency` | object[] | `domain`/`dsaparams` (요청과 동일 구조) |
| `adrender` | int | `0`=구매자/광고주가 렌더 안 함, `1`=렌더함 |

```json
{
  "regs": { "ext": { "dsa": {
    "dsarequired": 2, "pubrender": 0, "datatopub": 2,
    "transparency": [ { "domain": "dsp.example", "dsaparams": [1, 2] } ]
  } } }
}
```

---

## 7. 입찰 전 점검 흐름 / Pre-bid privacy gate

```mermaid
flowchart TD
    A[BidRequest 수신] --> B{regs.gpp 있나?}
    B -- 예 --> C[gpp_sid의 섹션 해석 → 관할권별 동의 확인]
    B -- 아니오 --> D{regs.gdpr=1?}
    D -- 예 --> E[user.consent 파싱: 내 벤더ID·목적 동의?]
    E -- 동의 --> OK[식별자/타겟팅 사용 가능]
    E -- 미동의/없음 --> NO[옵트아웃으로 처리: 식별자 미사용]
    D -- 아니오 --> F{us_privacy 옵트아웃?}
    F -- 예 --> NO
    F -- 아니오 --> G{coppa=1?}
    G -- 예 --> NO
    G -- 아니오 --> OK
```

> 실무 원칙: **불명확하면 보수적으로**(데이터 미사용) 처리. 규제 위반 리스크가 입찰 기회보다 큽니다.

---

## 8. 한 장 요약 / Cheat sheet

| 규제 | 필드 | 비고 |
|---|---|---|
| GDPR | `regs.gdpr` + `user.consent` (2.6 1급) | 동의 없으면 거부로 간주 |
| CCPA | `regs.us_privacy` (`"1YNN"`) (2.6 1급) | 4자리: ver/고지/옵트아웃/LSPA |
| GPP | `regs.gpp` + `regs.gpp_sid` | 1급(2.6-202211), `~`구분, `D`로 시작 |
| COPPA | `regs.coppa` | 1급, 아동 → 식별자 금지 |
| DSA | `regs.ext.dsa` + `bid.ext.dsa` | behalf/paid/transparency |

---

## 9. 다음으로 / Next

규제가 식별자 사용을 좌우하니, 이제 **식별자 자체**를 깊이 봅니다.
→ **[03 — 아이덴티티와 식별자](03-identity.md)**
