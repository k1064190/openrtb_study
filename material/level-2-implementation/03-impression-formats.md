# Level 2 · 03 — 광고 포맷: 배너·비디오·네이티브·오디오 / Impression Formats

> **이 문서에서 다루는 것**
> `imp` 안에 들어가는 4대 미디어 객체 — `Banner`, `Video`, `Native`, `Audio` — 의 핵심 필드와,
> CTV의 꽃인 **Ad Pod(광고 묶음)** 개념을 정리합니다.
> **선수 지식**: [02-BidRequest 해부](02-bidrequest-anatomy.md).

---

## 0. 큰 틀 / Orientation

임프레션은 "어떤 형태의 광고를 받을 자리인가"를 미디어 객체로 선언합니다.
`imp`에 이 중 하나(또는 여러 개)를 둘 수 있습니다.

```mermaid
graph LR
    IMP[imp] --> B[banner<br/>이미지/HTML]
    IMP --> V[video<br/>동영상/CTV]
    IMP --> N[native<br/>콘텐츠형]
    IMP --> A[audio<br/>팟캐스트/스트리밍]
```

각 객체에는 **소재가 갖춰야 할 제약**(크기·길이·코덱·차단 속성)이 담깁니다.
입찰자는 이 제약에 맞는 소재로만 입찰해야 합니다.

---

## 1. Banner — 배너

가장 오래된 디스플레이 포맷. 핵심은 **크기 협상**입니다.

| 필드 | 타입 | 설명 |
|---|---|---|
| `format` | object[] | **허용 크기 목록**(`Format`). 권장 표현 방식 |
| `w`, `h` | int | 단일 크기(레거시. `format` 사용 권장) |
| `btype` | int[] | 차단할 배너 타입(예: 4=iframe) |
| `battr` | int[] | 차단할 **소재 속성**(Creative Attributes, 예: 자동재생·확장형) |
| `pos` | int | 화면 위치(0=불명, 1=Above the Fold, 3=Below the Fold ...) |
| `mimes` | string[] | 허용 MIME(예: `image/jpeg`, HTML5) |
| `expdir` | int[] | 확장 가능 방향(확장형 배너) |
| `api` | int[] | 지원 API 프레임워크. [§5 열거값](#5-자주-쓰는-열거값-enumerations) |
| `topframe` | int | 최상위 프레임 노출 여부 |
| `vcm` | int | 컴패니언으로 쓰일 때 동시노출/슬라이드 모드 |
| `id` | string | 여러 배너 슬롯 구분용 |

### Format — 크기 표현

```json
"banner": {
  "format": [ {"w":300,"h":250}, {"w":320,"h":50} ],
  "pos": 1, "battr": [13], "api": [5,6]
}
```

- 고정 크기는 `w`/`h`로, 반응형은 비율로: `{"wratio":4,"hratio":1,"wmin":300}`.
- ⚠️ 과거의 `wmax/hmax/wmin/hmin`은 **deprecated** — `format` 배열을 쓰세요.

---

## 2. Video — 비디오

인스트림(콘텐츠 전후/중간)·아웃스트림(콘텐츠 밖)·CTV를 모두 포괄. 필드가 가장 많습니다.

| 필드 | 타입 | 필수 | 설명 |
|---|---|---|---|
| `mimes` | string[] | **required** | 허용 비디오 MIME(예: `video/mp4`) |
| `minduration`, `maxduration` | int | recommended | 광고 최소/최대 길이(초) |
| `protocols` | int[] | recommended | 지원 VAST 버전·래퍼. [§5](#5-자주-쓰는-열거값-enumerations) |
| `w`, `h` | int | recommended | 플레이어 크기 |
| `startdelay` | int | recommended | 시작 지연: `0`=pre-roll, `>0`=mid-roll(초), `-1`=generic mid, `-2`=post-roll |
| `plcmt` | int | recommended | **배치 유형**(2.6-202303 신규). 1=Instream, 2=Accompanying Content, 3=Interstitial, 4=No Content/Standalone |
| `placement` | int | optional | 구(舊) 배치 필드 — **deprecated**, `plcmt`로 대체 ⚠️ |
| `linearity` | int | optional | 1=Linear(인스트림), 2=Non-Linear(오버레이) |
| `skip` | int | optional | 건너뛰기 가능 여부. `skipmin`/`skipafter`로 조건 지정 |
| `playbackmethod` | int[] | optional | 재생 시작 방식(자동재생/클릭/사운드). [§5](#5-자주-쓰는-열거값-enumerations) |
| `playbackend` | int | optional | 재생 종료 조건 |
| `delivery` | int[] | optional | 전달 방식(1=Streaming, 2=Progressive, 3=Download) |
| `api` | int[] | optional | 지원 API(VPAID/OMID/MRAID 등) |
| `battr` | int[] | optional | 차단 소재 속성 |
| `minbitrate`, `maxbitrate` | int | optional | 비트레이트 한계 |
| `companionad` | object[] | optional | 동반 배너(`Banner` 배열) |
| `companiontype` | int[] | optional | 동반 소재 타입(VAST Companion) |
| `pos` | int | optional | 화면 위치 |

### 2.1 Ad Pod — CTV의 핵심 (2.6)

**Ad Pod**은 TV 광고 브레이크처럼 **여러 광고를 한 묶음**으로 파는 구조입니다. 2.6의 대표 기능.

| 필드 | 설명 |
|---|---|
| `podid` | 같은 광고 브레이크(pod)에 속한 임프레션 묶음 식별자 |
| `podseq` | 콘텐츠 내 pod 순서(-1=마지막, 0=아무데나, 1=처음...) |
| `slotinpod` | pod 내 이 슬롯의 위치 제약(처음/마지막/아무데나) |
| `maxseq` | pod에 들어갈 수 있는 최대 광고 수 |
| `poddur` | pod 전체 광고 시간(초) — 동적 pod에서 사용 |
| `rqddurs` | 허용되는 광고 길이(초) 목록 |
| `mincpmpersec` | 초당 최소 CPM(길이 기반 가격 기준) |
| `poddedupe` | pod 내 광고주/소재 중복 제거 정책(2.6-202402) |
| `durfloors` | **길이 구간별 최저가**(`DurFloor`, 2.6-202309). "15초 이하 X원, 30초 이하 Y원" |

> **pod의 3가지 유형**
> - **Structured(구조형)**: 슬롯 수·각 길이가 고정. 임프레션을 각각 명시.
> - **Dynamic(동적형)**: pod 총 길이(`poddur`)만 고정, 슬롯 수·길이는 입찰자가 채움.
> - **Hybrid(혼합형)**: 위 둘을 섞음.

---

## 3. Native — 네이티브

콘텐츠처럼 보이는 광고. 핵심은 **요청 자체가 또 다른 JSON 문자열로 중첩**된다는 점입니다.

| 필드 | 타입 | 필수 | 설명 |
|---|---|---|---|
| `request` | string | **required** | **Native Markup Request 객체를 직렬화한 문자열**(또는 객체). 어떤 자산(title/img/data)을 원하는지 기술 |
| `ver` | string | recommended | Native 스펙 버전(예: `"1.2"`) |
| `api` | int[] | optional | 지원 API |
| `battr` | int[] | optional | 차단 소재 속성 |

> ⚠️ **가장 헷갈리는 지점**: `imp.native.request`는 객체가 아니라 **JSON을 문자열로 인코딩한 값**입니다.
> Native는 OpenRTB 본문 안에 **별도의 Native 스펙(Native Ad Specification)** 메시지를 통째로 끼워 넣는 구조입니다.

요청하는 자산(asset)의 예: `title`(제목), `img`(메인 이미지/아이콘), `data`(설명·평점·CTA 텍스트), `video`.
응답에서는 입찰자가 이 자산들을 실제 값으로 채워 반환하고, 매체가 자기 디자인에 맞춰 조립·렌더링합니다.

---

## 4. Audio — 오디오

팟캐스트·음악 스트리밍 광고. `Video`와 구조가 비슷하되 오디오 고유 필드가 있습니다.

| 필드 | 타입 | 필수 | 설명 |
|---|---|---|---|
| `mimes` | string[] | **required** | 허용 오디오 MIME(예: `audio/mp4`) |
| `minduration`, `maxduration` | int | recommended | 광고 길이 |
| `protocols` | int[] | recommended | 지원 오디오 프로토콜(DAAST 등) |
| `startdelay` | int | optional | pre/mid/post-roll |
| `feed` | int | optional | 피드 유형(1=음악, 2=방송, 3=팟캐스트) |
| `stitched` | int | optional | 콘텐츠에 봉합(stitch)되어 전달되는지 |
| `nvol` | int | optional | 볼륨 정규화 모드 |
| `companionad`, `companiontype` | object[]/int[] | optional | 동반 배너 |
| `podid`, `podseq`, `rqddurs`, `maxseq`, `poddur` | — | optional | 오디오 Ad Pod(비디오와 유사) |

---

## 5. 자주 쓰는 열거값 / Enumerations

스펙에는 수많은 정수 열거 리스트가 있습니다. 입문/실무에서 자주 보는 것만 추립니다.
(전체 목록은 항상 [2.6 원문 스펙](https://github.com/InteractiveAdvertisingBureau/openrtb2.x/blob/main/2.6.md) 확인)

**`api`(API Frameworks)**: 3=MRAID-1, 5=MRAID-2, 6=MRAID-3, 7=OMID-1(Open Measurement) ...

**Video `protocols`**: 2=VAST 2.0, 3=VAST 3.0, 5=VAST 2.0 Wrapper, 6=VAST 3.0 Wrapper, 7=VAST 4.0, 8=VAST 4.0 Wrapper ...

**Video `playbackmethod`**: 1=페이지 로드 시 자동재생(소리 ON), 2=자동재생(소리 OFF), 3=클릭 시 재생, 4=마우스오버 재생, 5=뷰포트 진입 시(소리 ON), 6=뷰포트 진입 시(소리 OFF).

**Video `plcmt`(2.6)**: 1=Instream, 2=Accompanying Content, 3=Interstitial, 4=No Content/Standalone.

**`devicetype`**(요청 device): 1=Mobile/Tablet, 2=PC, 3=Connected TV, 4=Phone, 5=Tablet, 6=Connected Device, 7=Set Top Box, 8=OOH Device.

**`battr`(Creative Attributes, AdCOM 기준)** 예: 1=Audio Ad(Auto-Play), 6=In-Banner Video Ad(Auto-Play), 13=User Interactive, 16=Ad Provides Skip Button ... (차단하고 싶은 소재 특성을 지정) ⚠️ 구 2.5 열거값과 번호 의미가 다릅니다 — 2.6/AdCOM 목록 기준으로 확인하세요.

---

## 6. 한눈에 비교 / Quick compare

| | Banner | Video | Native | Audio |
|---|---|---|---|---|
| 핵심 협상 포인트 | 크기(`format`) | 길이·VAST·재생방식 | 자산 구성(`request`) | 길이·프로토콜 |
| 소재 형태 | 이미지/HTML | VAST XML | 자산 조립 | 오디오+VAST/DAAST |
| 대표 환경 | 웹/앱 디스플레이 | 인스트림·**CTV** | 피드·인앱 | 팟캐스트·스트리밍 |
| Ad Pod | — | ✅ | — | ✅ |

---

## 7. 다음으로 / Next

이제 "무엇을 파는가"를 다 봤습니다. 입찰자가 어떻게 **응답**하고 경매가 어떻게 정리되는지로 갑니다.
→ **[04 — BidResponse와 경매 처리](04-bidresponse-and-auction.md)**
