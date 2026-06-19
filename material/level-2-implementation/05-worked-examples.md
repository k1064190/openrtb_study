# Level 2 · 05 — 실전 JSON 예시 모음 / Worked Examples

> **이 문서에서 다루는 것**
> 지금까지 본 객체들이 실제로 어떻게 조립되는지, **완결된 요청·응답 한 쌍**을 주석과 함께 읽습니다.
> 배너(웹) → 비디오(CTV Ad Pod) → 네이티브(앱) → 무입찰 순.
> **선수 지식**: [02](02-bidrequest-anatomy.md)~[04](04-bidresponse-and-auction.md).

> 모든 예시는 학습용 합성 데이터입니다. 실제 ID·도메인은 가공된 값입니다.

---

## 1. 배너 (웹 디스플레이) / Banner on web

### 1.1 BidRequest

```jsonc
{
  "id": "1Af3d-req-001",          // 경매 ID (= ${AUCTION_ID})
  "at": 1,                         // 1차가 경매
  "tmax": 120,                     // 120ms 안에 응답 요망
  "cur": ["USD"],
  "imp": [{
    "id": "1",                     // 임프레션 식별자 (= ${AUCTION_IMP_ID})
    "tagid": "homepage-top",
    "bidfloor": 0.50,              // 최저 CPM $0.50
    "bidfloorcur": "USD",
    "secure": 1,                   // HTTPS 소재 필수
    "banner": {
      "format": [                  // 두 크기 중 아무거나 OK
        {"w": 300, "h": 250},
        {"w": 320, "h": 50}
      ],
      "pos": 1,                    // Above the Fold
      "battr": [13],               // 13=User Interactive 소재 차단
      "api": [5, 6]                // MRAID-2, MRAID-3 지원
    }
  }],
  "site": {
    "id": "site-77",
    "domain": "news.example",
    "page": "https://news.example/world/article-123",
    "cat": ["IAB12"],             // News
    "publisher": {"id": "pub-9", "domain": "example.com"}
  },
  "device": {
    "ua": "Mozilla/5.0 ...",
    "ip": "203.0.113.5",
    "devicetype": 2,               // PC
    "os": "Windows", "language": "ko",
    "geo": {"country": "KOR", "city": "Seoul", "type": 2}
  },
  "user": {"id": "exch-user-abc"},
  "source": {"fd": 0, "tid": "txn-555"},
  "regs": {"gdpr": 0}              // GDPR 비적용 (2.6 1급 필드)
}
```

### 1.2 BidResponse (입찰함)

```jsonc
{
  "id": "1Af3d-req-001",          // 요청 id 반향
  "cur": "USD",
  "seatbid": [{
    "seat": "buyer-42",            // 입찰 좌석
    "bid": [{
      "id": "bid-aaa",
      "impid": "1",                // imp.id "1"에 대한 입찰
      "price": 1.20,               // $1.20 CPM (floor 0.50 통과)
      "adm": "<div><a href=\"...\"><img src=\"https://cdn.dsp.example/c/9981.jpg\"></a></div>",
      "adomain": ["example-brand.com"],
      "crid": "creative-9981",
      "mtype": 1,                  // Banner
      "w": 300, "h": 250,
      "nurl": "https://dsp.example/win?imp=${AUCTION_IMP_ID}&p=${AUCTION_PRICE}",
      "burl": "https://dsp.example/bill?p=${AUCTION_PRICE}",
      "lurl": "https://dsp.example/loss?r=${AUCTION_LOSS}"
    }]
  }]
}
```

> 읽는 법: 좌석 `buyer-42`가 임프레션 `"1"`을 **$1.20**에, `creative-9981` 소재로 사겠다고 응답.
> 이기면 거래소가 `nurl`을 호출하며 `${AUCTION_PRICE}` 자리에 정산가를, `${AUCTION_IMP_ID}`에 `"1"`을 치환.

---

## 2. 비디오 (CTV Ad Pod) / Video CTV with Ad Pod

CTV 광고 브레이크: **하나의 pod에 2개 슬롯**을 묶어 요청하는 예.

### 2.1 BidRequest (Structured Pod)

```jsonc
{
  "id": "ctv-req-9",
  "at": 1,
  "tmax": 300,
  "imp": [
    {
      "id": "1",
      "bidfloor": 15.0,
      "video": {
        "mimes": ["video/mp4"],
        "protocols": [7, 8],       // VAST 4.0 / 4.0 Wrapper
        "w": 1920, "h": 1080,
        "minduration": 15, "maxduration": 30,
        "startdelay": 0,           // pre-roll
        "plcmt": 1,                // Instream
        "linearity": 1,
        "podid": "break-1",        // 같은 광고 브레이크
        "podseq": 1,               // 첫 pod
        "slotinpod": 1,            // pod의 첫 슬롯
        "maxseq": 2
      }
    },
    {
      "id": "2",
      "bidfloor": 15.0,
      "video": {
        "mimes": ["video/mp4"],
        "protocols": [7, 8],
        "w": 1920, "h": 1080,
        "minduration": 15, "maxduration": 30,
        "startdelay": 0, "plcmt": 1, "linearity": 1,
        "podid": "break-1",        // 같은 pod
        "podseq": 1,
        "slotinpod": -1            // pod의 마지막 슬롯
      }
    }
  ],
  "app": {
    "id": "app-tv-1",
    "bundle": "com.example.streamtv",
    "name": "StreamTV",
    "storeurl": "https://play.google.com/store/apps/details?id=com.example.streamtv",
    "content": {
      "title": "Documentary S2E4",
      "genre": "Documentary",
      "livestream": 0,
      "len": 2700
    },
    "publisher": {"id": "pub-ctv"}
  },
  "device": {"devicetype": 3, "make": "Samsung", "ifa": "AAAA-IFA-1111", "lmt": 0},
  "source": {
    "schain": {                    // 공급망 (L3-04 참고)
      "complete": 1, "ver": "1.0",
      "nodes": [
        {"asi": "exchange.example", "sid": "pub-ctv", "hp": 1}
      ]
    }
  }
}
```

### 2.2 BidResponse (두 슬롯 모두 입찰)

```jsonc
{
  "id": "ctv-req-9",
  "cur": "USD",
  "seatbid": [{
    "seat": "ctv-buyer",
    "bid": [
      {
        "id": "b1", "impid": "1", "price": 22.0,
        "adm": "<VAST version=\"4.0\">...</VAST>",
        "adomain": ["auto-brand.com"], "crid": "ctv-cr-1",
        "mtype": 2, "dur": 30, "slotinpod": 1,
        "nurl": "https://dsp.example/w?p=${AUCTION_PRICE}&imp=${AUCTION_IMP_ID}"
      },
      {
        "id": "b2", "impid": "2", "price": 19.5,
        "adm": "<VAST version=\"4.0\">...</VAST>",
        "adomain": ["food-brand.com"], "crid": "ctv-cr-2",
        "mtype": 2, "dur": 15, "slotinpod": -1
      }
    ]
  }]
}
```

> 포인트: 두 `bid`가 각각 `impid` `"1"`, `"2"`를 채워 **pod의 두 슬롯을 모두** 노린다.
> `dur`로 소재 길이를 알려 pod 길이/정산에 쓰이고, `adomain`이 슬롯마다 달라 **광고주 중복**을
> 거래소가 `poddedupe` 정책으로 거를 수 있다.

---

## 3. 네이티브 (앱) / Native in-app

핵심: `imp.native.request`가 **문자열로 인코딩된 또 하나의 JSON**이라는 점.

### 3.1 BidRequest

```jsonc
{
  "id": "nat-req-3",
  "at": 1,
  "imp": [{
    "id": "1",
    "bidfloor": 0.8,
    "native": {
      "ver": "1.2",
      // ↓ 값이 객체가 아니라 "문자열"임에 주목 (Native Markup Request를 직렬화)
      "request": "{\"ver\":\"1.2\",\"assets\":[{\"id\":1,\"required\":1,\"title\":{\"len\":90}},{\"id\":2,\"required\":1,\"img\":{\"type\":3,\"wmin\":600,\"hmin\":400}},{\"id\":3,\"data\":{\"type\":2,\"len\":140}}]}"
    }
  }],
  "app": {"bundle": "com.example.reader", "name": "Reader"},
  "device": {"devicetype": 4, "os": "iOS", "ifa": "BBBB-IFA-2222", "lmt": 0}
}
```

`request` 안을 풀어보면 매체가 요청하는 자산은:
- `asset 1`: 제목(title), 최대 90자, 필수
- `asset 2`: 메인 이미지(type 3=Main), 최소 600×400, 필수
- `asset 3`: 본문 설명(data type 2=desc), 최대 140자

### 3.2 BidResponse

`adm` 역시 **Native Markup Response를 직렬화한 문자열**입니다.

```jsonc
{
  "id": "nat-req-3", "cur": "USD",
  "seatbid": [{
    "seat": "native-buyer",
    "bid": [{
      "id": "nb1", "impid": "1", "price": 1.6,
      "adomain": ["shop-brand.com"], "crid": "nat-cr-7", "mtype": 4,
      "adm": "{\"ver\":\"1.2\",\"assets\":[{\"id\":1,\"title\":{\"text\":\"여름 세일 최대 50%\"}},{\"id\":2,\"img\":{\"url\":\"https://cdn.dsp.example/n/7.jpg\",\"w\":600,\"h\":400}},{\"id\":3,\"data\":{\"value\":\"오늘만 무료배송\"}}],\"link\":{\"url\":\"https://shop-brand.com/sale\"}}"
    }]
  }]
}
```

> 매체는 이 자산들(제목/이미지/설명/링크)을 받아 **자기 앱 디자인에 맞게 조립**해 렌더링합니다.
> 그래서 같은 광고라도 매체마다 다르게 보입니다 — 이것이 "네이티브"의 본질.

---

## 4. 무입찰 / No bid

가장 흔한 응답. 두 가지 방식:

**(A) HTTP 204 — 본문 없음 (권장)**
```http
HTTP/1.1 204 No Content
```

**(B) 사유를 담은 200 응답**
```jsonc
{ "id": "1Af3d-req-001", "nbr": 2 }   // nbr 2 = Invalid Request 예시
```

> 대량 트래픽에서는 (A) 204가 파싱 비용이 없어 효율적입니다. 진단이 필요할 때만 (B)를 씁니다.

---

## 5. 직접 해보기 / Try it

학습 점검용 연습:

1. 위 **배너 요청**에서 `at`을 `2`로 바꾸면 정산가 계산은 어떻게 달라질까? ([L3-01](../level-3-advanced/01-auction-pricing-deep.md))
2. **CTV 요청**의 `schain.complete`가 `0`이라면 무엇을 의심해야 할까? ([L3-04](../level-3-advanced/04-supply-chain.md))
3. 요청에 `regs.gdpr=1`, `regs.gpp`가 있다면 입찰 전에 무엇을 확인해야 할까? ([L3-02](../level-3-advanced/02-privacy-regulatory.md))

---

## 6. 다음으로 / Next

Level 2를 마쳤습니다. 이제 같은 주제를 **현업 깊이**로 다시 봅니다.
→ **[Level 3-01 경매·가격 심화](../level-3-advanced/01-auction-pricing-deep.md)**
