# Level 3 · 05 — OpenRTB 3.0과 AdCOM / OpenRTB 3.0 & AdCOM

> **이 문서에서 다루는 것**
> 버전 이력 한눈에, OpenRTB 3.0의 **계층형(layered) 아키텍처**, 분리된 도메인 모델 **AdCOM**,
> 함께 나온 **Ad Management API**, 그리고 "왜 실무는 여전히 2.x인가".
> **선수 지식**: Level 2 전체(2.x 구조를 알아야 3.0의 의도가 보입니다).

---

## 1. 버전 이력 한눈에 / Version timeline

| 버전 | 연도 | 핵심 변화 |
|---|---|---|
| 1.0 | 2011 | 최초 "OpenRTB Mobile"(모바일 전용). ※ 2010년엔 별도 블록리스트 1.0 |
| 2.0 | 2011 | 디스플레이·모바일·비디오를 **하나로 통합**한 첫 스펙 |
| 2.1 | 2012 | IAB 표준으로 채택 |
| 2.2 | 2014 | **PMP/다이렉트 딜**(Deal/PMP), 규제 신호(`coppa`) |
| 2.3 | 2015 | **Native** 광고 유닛 지원 |
| 2.4 | 2016 | **Audio** 광고 유닛, 스킵 비디오 등 |
| 2.5 | 2016/2017 | **헤더비딩 신호**, 과금/패찰 통지(`burl`/`lurl`), Metric, `schain`(`Source.ext.schain`) |
| **2.6** | 2022~ | **CTV Ad Pod**, 구조화 UA(`sua`), 이후 월별 날짜 릴리스로 계속 확장 |
| 3.0 | 2018 확정 | **계층형 재설계** + AdCOM 분리. 하위호환 깨짐 → 채택 미미 |

### 2.6 이후 주요 날짜 릴리스 (`2.6-YYYYMM`)
> 2.6-202211부터 **파괴적 변경에만 버전이 오르고**, 그 외엔 월별 날짜 릴리스로 배포됩니다.

| 릴리스 | 추가 |
|---|---|
| 2.6-202211 | **DOOH 객체**, **GPP**(`regs.gpp`/`gpp_sid`), `inventorypartnerdomain` 승격 |
| 2.6-202303 | **Refresh/RefSettings**(슬롯 새로고침), `plcmt` 신설(`placement` deprecate), `${AUCTION_IMP_TS}` |
| 2.6-202309 | **DurFloor**(길이 기반 floor), `acat`(허용 광고주 카테고리) |
| 2.6-202402 | `poddedupe`(pod 중복 제거) |
| 2.6-202409 | EID 식별자 속성(`matcher`/`inserter`/`mm`), 쿠키싱크/ID 브리징 부록 |
| 2.6-202501 | Content `gtax`/`genres`, Content Taxonomy 3.1 |

> 거버넌스: 스펙은 **IAB Tech Lab**이 관리하며, 정본은 GitHub
> (`InteractiveAdvertisingBureau/openrtb2.x`)에 있고 **CC BY 3.0** 라이선스입니다.

---

## 2. OpenRTB 3.0의 핵심 아이디어 / The big idea

2.x는 모든 것이 한 스펙에 뭉쳐 있어, 한 부분(예: 광고 객체 모델)을 바꾸려면 스펙 전체를 건드려야 했습니다.
3.0은 이를 **독립적으로 진화하는 계층(layers)** 으로 쪼갰습니다.

```mermaid
graph TD
    L1["Layer 1 — Transport<br/>(바이트 전송: HTTP, TLS 1.2+)"]
    L2["Layer 2 — Format<br/>(인코딩: JSON 기본, ProtoBuf/Avro 가능)"]
    L3["Layer 3 — Transaction<br/>(경매 프로토콜: Ad Request/Response, 통지)"]
    L4["Layer 4 — Domain<br/>(거래 대상 기술: 광고·지면·사용자·기기 → 기본 AdCOM)"]
    L1 --> L2 --> L3 --> L4
    classDef d fill:#ede9fe,stroke:#7c3aed;
    class L1,L2,L3,L4 d;
```

> ⚠️ **자주 보는 단순화 vs 정본**: "3계층(전송/요청·응답/도메인)"으로 요약되는 자료가 많지만,
> **정본 스펙은 4계층**입니다 — 전송(Layer-1)과 포맷(Layer-2)을 분리하고, 거래(Layer-3)와 도메인(Layer-4)을 나눕니다.

핵심 효과: **거래 프로토콜(Layer-3)** 과 **거래 대상 모델(Layer-4)** 이 분리되어,
도메인 객체를 OpenRTB 밖의 다른 스펙(Ad Management API 등)에서도 **재사용**할 수 있게 됩니다.

---

## 3. AdCOM — 분리된 도메인 모델

**AdCOM(Advertising Common Object Model)** 은 3.0이 OpenRTB에서 떼어낸 **공용 객체 모델**입니다.
"광고(ad)·지면(placement)·사용자(user)·기기(device)·사이트(site)·퍼블리셔" 같은 객체를
OpenRTB 전용이 아니라 **여러 IAB 스펙이 공유**하도록 만든 것.

- 3.0에서 AdCOM은 **기본 도메인(Layer-4) 스펙**입니다.
- 3.0 루트 객체는 `domainspec`/`domainver`로 어떤 도메인 스펙을 쓰는지 가리키고,
  요청/응답은 `context`(site/user/device 맥락)와 `item`/`spec`/`media` 등으로 AdCOM 객체를 참조합니다.
- **AdCOM 1.0**이 3.0과 함께 2018년 확정(CC BY 3.0).

> ⚠️ **흔한 오해 교정**: "Loss Reason Codes가 AdCOM에 있다"는 말이 많지만, 실제 목록은 **OpenRTB 3.0** 문서에
> 있습니다. AdCOM 1.0에는 그 리스트가 없습니다. (2.6의 `${AUCTION_LOSS}`도 "OpenRTB 3.0의 목록"을 참조.)

---

## 4. Ad Management API

3.0과 같은 2018년 물결에서 함께 확정된 **Ad Management API 1.0**은 소재(creative) 등록·심사·관리를
표준화하는 API입니다. 계층형 설계 덕에 OpenRTB 3.0·Ad Management API·OpenDirect 등이
**AdCOM이라는 공통 객체 어휘**를 공유하도록 의도됐습니다("OpenMedia" 스위트).

---

## 5. 왜 실무는 여전히 2.x인가 / Why 2.x still dominates

```mermaid
graph TD
    A[3.0은 하위호환 깨짐] --> WHY[마이그레이션 부담 큼]
    B[2.x가 핵심 기능 흡수<br/>schain·CTV·identity] --> WHY
    C[업계 우선순위가 다른 곳에<br/>프라이버시·쿠키·IDFA] --> WHY
    WHY --> RESULT[현실: 유지되는 2.x로 수렴<br/>3.0에서 실제 재사용된 건 주로 AdCOM]
```

1. **하위호환 단절**: 공급망에 버전이 섞여 있으면 3.0 전환은 전 구간 코드 재작성을 요구 — 강력한 장벽.
2. **2.x가 급한 기능을 back-port**: 가장 원하던 3.0 기능(특히 **SupplyChain/`schain`**, CTV, identity)을
   호환 유지되는 2.x에 도입 → 굳이 갈아탈 유인이 사라짐.
3. **다른 전선이 더 급함**: GDPR/CCPA/GPP, 서드파티 쿠키 종말, IDFA 변화에 엔지니어링 자원이 쏠림.

결론: 업계는 **유지·확장되는 OpenRTB 2.x 라인**으로 수렴했고, 3.0에서 현실적으로 재사용된 건
주로 **AdCOM**입니다. 그래서 "OpenRTB 공부 = 사실상 2.6 공부"가 됩니다.

> 참고(미확정): 3.0 확정 시점은 2018년 11월 발표가 정설이나, 일부 IAB PDF가 "June 2020"으로 표기되어
> 혼선이 있습니다. 정확한 날짜 인용이 필요하면 원문 PDF 메타데이터를 직접 확인하세요.

---

## 6. 한 장 요약 / Cheat sheet

- 2.x: 단일 스펙, 실무 표준. **2.6 + 월별 날짜 릴리스**가 현재 살아있는 라인.
- 3.0: 4계층(전송/포맷/거래/도메인) 재설계 + AdCOM 분리. 2018 확정. **하위호환 깨져 채택 미미**.
- AdCOM: 재사용 가능한 공용 도메인 객체 모델. 3.0의 진짜 유산.
- Loss Reason Codes는 **3.0 문서**에 있음(AdCOM 아님).

---

## 7. 다음으로 / Next

스펙 전체를 봤으니, 현업에서 발을 헛디디기 쉬운 **엣지케이스와 베스트 프랙티스**로 마무리합니다.
→ **[06 — 엣지케이스와 베스트 프랙티스](06-edge-cases.md)**
