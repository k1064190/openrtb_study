# Level 2 · 02 — BidRequest 해부 / Anatomy of a BidRequest

> **이 문서에서 다루는 것**
> 입찰 요청(`BidRequest`)의 객체 구조 전체를 트리로 펼치고, 각 객체의 핵심 필드를 표로 정리합니다.
> 광고 포맷 객체(Banner/Video/Native/Audio)는 분량상 [03-광고 포맷](03-impression-formats.md)에서 따로 다룹니다.
> **선수 지식**: [01-프로토콜 기본기](01-protocol-basics.md).

---

## 1. 객체 트리 / The object tree

`BidRequest`는 러시아 인형(마트료시카)처럼 객체가 객체를 품는 구조입니다. 전체 윤곽:

```mermaid
graph TD
    BR[BidRequest] --> IMP["imp[] (1개 이상, 필수)"]
    BR --> DIST{"배포 채널<br/>(셋 중 하나)"}
    DIST --> SITE[site]
    DIST --> APP[app]
    DIST --> DOOH[dooh]
    BR --> DEV[device]
    BR --> USER[user]
    BR --> SRC[source]
    BR --> REGS[regs]

    IMP --> BAN[banner]
    IMP --> VID[video]
    IMP --> NAT[native]
    IMP --> AUD[audio]
    IMP --> PMP[pmp → deals#91;#93;]

    SITE --> PUB[publisher]
    SITE --> CON[content]
    APP --> PUB
    APP --> CON
    DEV --> GEO[geo]
    USER --> DATA["data[] → segment[]"]

    classDef req fill:#fee2e2,stroke:#dc2626;
    class IMP req;
```

> **가장 중요한 규칙 2가지**
> 1. `imp` 배열은 **반드시 1개 이상** 있어야 합니다(팔 게 없으면 요청 자체가 무의미).
> 2. 배포 채널은 `site`(웹) · `app`(앱) · `dooh`(옥외) 중 **하나만** 채웁니다.

---

## 2. BidRequest 최상위 필드 / Top-level fields

| 필드 Field | 타입 Type | 필수 Req | 설명 Description |
|---|---|---|---|
| `id` | string | **required** | 이 입찰 요청의 고유 ID(거래소 발급). 통지 매크로 `${AUCTION_ID}`의 값 |
| `imp` | object[] | **required** | 판매 대상 임프레션 배열(1개 이상). [§3](#3-imp--파는-대상) |
| `site` | object | * | 웹 매체일 때. [§4](#4-site--app--dooh--배포-채널) |
| `app` | object | * | 앱 매체일 때 |
| `dooh` | object | * | 디지털 옥외(DOOH)일 때 (2.6-202211 추가) |
| `device` | object | recommended | 기기/브라우저 정보. [§5](#5-device--기기) |
| `user` | object | recommended | 사용자 정보. [§6](#6-user--사용자) |
| `test` | int | optional | `1`이면 테스트 모드(과금/집계 금지) |
| `at` | int | optional | 경매 타입. `1`=1차가, `2`=2차가(기본). [04-경매](04-bidresponse-and-auction.md) |
| `tmax` | int | optional | 응답 제한시간(ms) |
| `wseat` / `bseat` | string[] | optional | 허용/차단할 입찰자 좌석(seat) 화이트/블랙리스트 |
| `cur` | string[] | optional | 허용 통화. 기본 `["USD"]` |
| `wlang` / `wlangb` | string[] | optional | 허용 콘텐츠 언어(ISO-639). `wlangb`는 IETF BCP-47 |
| `bcat` | string[] | optional | 차단할 광고 카테고리(IAB Content Taxonomy) |
| `cattax` | int | optional | `bcat`/카테고리들이 쓰는 분류 체계 버전 |
| `badv` | string[] | optional | 차단할 광고주 도메인 |
| `bapp` | string[] | optional | 차단할 광고 앱(번들 ID) |
| `acat` | string[] | optional | 허용 광고주 카테고리(2.6-202309 추가) |
| `source` | object | recommended | 거래/공급망 메타데이터. [§7](#7-source--거래-출처와-공급망) |
| `regs` | object | recommended | 규제 신호(GDPR/CCPA/GPP 등). [§8](#8-regs--규제-신호) |
| `ext` | object | optional | 거래소별 비표준 확장 |

> `*` 배포 채널 3개는 "셋 중 하나"라는 의미의 조건부 필수.

---

## 3. imp — 파는 대상 / The impression

`imp` 객체 하나가 **광고 한 칸**을 나타냅니다. 한 요청에 여러 칸을 묶어 팔 수도 있습니다(멀티 임프레션).

| 필드 Field | 타입 | 필수 | 설명 |
|---|---|---|---|
| `id` | string | **required** | 요청 내 임프레션 식별자(보통 `"1"`,`"2"`...). `${AUCTION_IMP_ID}` |
| `banner` | object | * | 배너 자리일 때 → [03](03-impression-formats.md) |
| `video` | object | * | 비디오 자리일 때 → [03](03-impression-formats.md) |
| `audio` | object | * | 오디오 자리일 때 → [03](03-impression-formats.md) |
| `native` | object | * | 네이티브 자리일 때 → [03](03-impression-formats.md) |
| `pmp` | object | optional | 비공개 거래(딜) 정보. [§3.1](#31-pmp--deal--비공개-거래) |
| `bidfloor` | float | optional | 최저 입찰가(CPM). 기본 `0` |
| `bidfloorcur` | string | optional | `bidfloor`의 통화. 기본 `"USD"` |
| `instl` | int | optional | `1`=전면 광고(interstitial) |
| `tagid` | string | optional | 매체 측 광고 슬롯 식별자 |
| `secure` | int | optional | `1`=HTTPS 소재 필수 |
| `rwdd` | int | optional | `1`=보상형 광고(rewarded). (2.6에서 `imp.rwdd`로 승격) |
| `exp` | int | optional | 낙찰~노출 사이 허용 지연(초). 사전 캐싱 시나리오용 |
| `metric` | object[] | optional | 뷰어빌리티·CTR 등 과거 성과 지표(`Metric`) |
| `qty` | object | optional | DOOH 등 다중 노출 수량(`Qty`) |
| `refresh` | object | optional | 슬롯 자동 새로고침 정보(`Refresh`, 2.6-202303) |
| `ext` | object | optional | 확장 |

> ⚠️ `imp`에는 `banner`/`video`/`audio`/`native` 중 **하나 이상**이 있어야 합니다.
> 둘 이상 동시에 두면 "이 자리에 어떤 포맷이든 받겠다"는 멀티포맷 요청이 됩니다.

### 3.1 pmp → Deal — 비공개 거래

`pmp`(Private Marketplace)는 사전 합의된 **딜(Deal)** 을 임프레션에 붙입니다.

| 객체.필드 | 타입 | 설명 |
|---|---|---|
| `pmp.private_auction` | int | `1`이면 이 임프레션은 **딜 입찰만** 받는 비공개 경매 |
| `pmp.deals[]` | object[] | 적용 가능한 딜 목록 |
| `deal.id` | string | **(필수)** 딜 식별자. 응답의 `bid.dealid`와 매칭 |
| `deal.bidfloor` | float | 이 딜의 최저가 |
| `deal.at` | int | 딜별 경매 타입 override. `3`=`bidfloor`가 곧 합의된 고정가 ⚠️ |
| `deal.wseat` | string[] | 이 딜에 입찰 가능한 좌석 |

> ⚠️ **자주 틀리는 점**: `at=3`(고정 딜가)은 **`BidRequest.at`이 아니라 `Deal.at`** 에만 존재합니다.
> 최상위 `at`은 `1`,`2`, 또는 거래소 정의값(`500+`)뿐입니다. → [04](04-bidresponse-and-auction.md)

---

## 4. site / app / dooh — 배포 채널

"이 임프레션이 어디서 발생했나"를 기술합니다. **셋 중 하나만** 채웁니다.

### 4.1 Site (웹)

| 필드 | 타입 | 설명 |
|---|---|---|
| `id` | string | 거래소 내 사이트 ID |
| `name`, `domain` | string | 사이트 이름, 도메인 |
| `page`, `ref` | string | 임프레션이 난 페이지 URL, 리퍼러 |
| `cat`, `pagecat`, `sectioncat` | string[] | 사이트/페이지/섹션 카테고리 |
| `mobile` | int | 모바일 최적화 사이트 여부 |
| `privacypolicy` | int | 개인정보 처리방침 보유 여부 |
| `publisher` | object | 매체사(`Publisher`) |
| `content` | object | 페이지 콘텐츠(`Content`) |
| `inventorypartnerdomain` | string | 인벤토리 파트너 도메인(공급망 검증용, 2.6-202211 승격) |

### 4.2 App (앱)

`Site`와 거의 같되 앱 고유 필드가 추가됩니다.

| 필드 | 타입 | 설명 |
|---|---|---|
| `bundle` | string | 앱 번들/패키지 ID (예: 안드로이드 `com.example.app`). **사기 검증 핵심** |
| `storeurl` | string | 앱스토어 URL (app-ads.txt 크롤링 기준) |
| `ver`, `paid` | string/int | 앱 버전, 유료 앱 여부 |
| `publisher`, `content` | object | `Site`와 동일 |

### 4.3 DOOH (디지털 옥외, 2.6-202211)
옥외 사이니지용. `venuetype`, `venuetypetax` 등 장소 분류 필드를 가집니다. CTV·DOOH는 다중 노출(`qty`)·
멀티플라이어 매크로(`${AUCTION_MULTIPLIER}`)와 함께 쓰입니다.

### 4.4 Publisher / Content (공통 하위 객체)

- **`Publisher`**: `id`, `name`, `domain`, `cat` — 매체사 정보.
- **`Content`**: `id`, `title`, `series`, `season`, `episode`, `genre`, `cat`, `livestream`, `len`(길이/초),
  `language`, `contentrating`, `producer`(제작자), `network`, `channel` 등 — **콘텐츠 자체**의 메타데이터.
  CTV/비디오에서 "어떤 프로그램에 붙는 광고인가"를 알려 타겟팅·브랜드 안전성에 쓰입니다.

---

## 5. device — 기기

사용자의 단말/브라우저 정보. 타겟팅과 소재 호환성 판단의 핵심입니다.

| 필드 | 타입 | 설명 |
|---|---|---|
| `ua` | string | User-Agent 문자열(레거시) |
| `sua` | object | **구조화된 UA**(`UserAgent`, 클라이언트 힌트 기반, 2.6 추가). `ua`보다 권장 |
| `ip` / `ipv6` | string | IP 주소(지오·사기 탐지). 프라이버시상 절삭될 수 있음 |
| `geo` | object | 위치 정보(`Geo`). [§5.1](#51-geo) |
| `devicetype` | int | 기기 유형(1=Mobile/Tablet, 2=PC, 3=Connected TV, ...) |
| `make`, `model`, `os`, `osv`, `hwv` | string | 제조사/모델/OS/버전/HW버전 |
| `h`, `w`, `ppi`, `pxratio` | int/float | 화면 크기/밀도 |
| `connectiontype`, `carrier`, `mccmnc` | int/string | 연결 종류, 통신사 |
| `lmt` | int | `1`=광고 추적 제한(Limit Ad Tracking) ⚠️ 식별자 사용 자제 신호 |
| `dnt` | int | `1`=Do Not Track |
| `ifa` | string | 광고 식별자(iOS IDFA / Android AAID). [L3-03](../level-3-advanced/03-identity.md) |
| `language`, `langb` | string | 기기 언어 |

### 5.1 Geo

`Device.geo`(기기 위치)와 `User.geo`(사용자 등록 위치)로 둘 다 존재할 수 있습니다.

| 필드 | 설명 |
|---|---|
| `lat`, `lon` | 위경도 |
| `type` | 위치 출처(1=GPS, 2=IP, 3=User-provided) |
| `country`, `region`, `metro`, `city`, `zip` | 국가(ISO-3166)·지역·도시·우편번호 |
| `utcoffset` | UTC 오프셋(분) |

---

## 6. user — 사용자

| 필드 | 타입 | 설명 |
|---|---|---|
| `id` | string | 거래소 측 사용자 ID(쿠키/플랫폼 ID) |
| `buyeruid` | string | **이 입찰자 전용**으로 매핑된 사용자 ID(쿠키 싱크 산물) |
| `keywords` | string | 관심사 키워드 |
| `data` | object[] | 제3자/거래소 데이터 세그먼트(`Data`). [§6.1](#61-data--segment) |
| `consent` | string | **TCF 동의 문자열**. 2.6 1급 `User.consent`(구 `User.ext.consent`). [L3-02](../level-3-advanced/02-privacy-regulatory.md) |
| `eids` | object[] | **확장 식별자**(UID2 등). [L3-03](../level-3-advanced/03-identity.md) |
| `geo` | object | 사용자 등록 위치 |
| `yob`, `gender` | int/string | 출생연도/성별 — **deprecated**(프라이버시 강화로 사용 지양) ⚠️ |

### 6.1 Data → Segment

데이터 공급의 표준 형태. "어떤 출처가, 어떤 분류를 부여했나"를 표현합니다.

```text
user.data[]            ← 데이터 출처 단위 (Data)
  ├─ id, name          ← 데이터 제공자
  └─ segment[]         ← 부여된 세그먼트들 (Segment)
       └─ id, name, value   예: {"id":"auto-intender","value":"1"}
```

---

## 7. source — 거래 출처와 공급망

거래의 "기술적 출처"와 **공급망(supply chain)** 을 담습니다.

| 필드 | 타입 | 설명 |
|---|---|---|
| `fd` | int | 최종 판매 결정 주체(`0`=거래소, `1`=업스트림 소스) |
| `tid` | string | 거래(transaction) ID — 한 임프레션이 여러 경로로 갈 때 동일성 추적 |
| `pchain` | string | 결제 ID 체인(레거시) |
| `schain` | object | **SupplyChain 객체**(공급망 노드들). 2.6에서 `Source.schain`으로 승격 ⚠️ |

> `schain`은 사기·스푸핑 방지의 핵심입니다. 노드 구조와 `sellers.json`/`ads.txt` 연계는
> [L3-04 공급망 투명성](../level-3-advanced/04-supply-chain.md)에서 상세히.
> (2.5에서는 `Source.ext.schain`이었다가 2.6에서 1급 필드 `Source.schain`이 됨.)

---

## 8. regs — 규제 신호

이 요청에 어떤 규제가 적용되는지 알립니다. 입찰자는 이를 보고 데이터 사용 범위를 정해야 합니다.

| 필드 | 타입 | 설명 |
|---|---|---|
| `coppa` | int | 미국 아동 보호(COPPA) 대상 여부(1급 필드) |
| `gpp` | string | **GPP 통합 동의 문자열**(2.6-202211) |
| `gpp_sid` | int[] | 적용되는 GPP 섹션 ID 배열 |
| `gdpr` | int | GDPR 적용 여부(0/1). 2.6 1급(구 `ext.gdpr`) |
| `us_privacy` | string | CCPA/US Privacy 문자열(예: `"1YNN"`). 2.6 1급(구 `ext.us_privacy`) |
| `ext.dsa` | object | EU DSA 투명성 정보(커뮤니티 확장) |

> 각 신호의 정확한 의미·예시는 [L3-02 프라이버시와 규제](../level-3-advanced/02-privacy-regulatory.md)에서 풀어 설명합니다.

---

## 9. ext — 확장의 철학

거의 **모든 객체에 `ext`** 가 있습니다. 스펙에 없는 정보(거래소 고유 신호, 베타 기능)는 여기에 담깁니다.
GPP·schain·DSA 같은 기능도 처음엔 `ext`로 등장했다가, 안정화되면 1급 필드로 승격되는 패턴을 반복합니다.

> 실무 팁: 새 신호를 만나면 "이게 1급 필드인지 `ext`인지"를 항상 확인하세요. 전환기에는 둘 다 등장합니다.

---

## 10. 다음으로 / Next

요청의 뼈대를 봤으니, 임프레션 안의 **광고 포맷 객체**를 자세히 엽니다.
→ **[03 — 광고 포맷: 배너·비디오·네이티브·오디오](03-impression-formats.md)**
