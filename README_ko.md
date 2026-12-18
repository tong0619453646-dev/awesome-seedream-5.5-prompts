<div align="center">

<a href="https://apiko.app/ko/seedream-5-5-prompts?utm_source=github&utm_medium=banner&utm_campaign=awesome-seedream-5.5-prompts"><img src="assets/banner.jpg" alt="Awesome Seedream 5.5 프롬프트" width="100%"></a>

[![License: CC BY 4.0](https://img.shields.io/badge/License-CC_BY_4.0-lightgrey)](LICENSE)
[![Prompts](https://img.shields.io/badge/Prompts-75_cases-111111)](README_ko.md#menu)
[![Try Seedream 5.5 on APIKO](https://img.shields.io/badge/Try_Seedream_5.5-on_APIKO-4F46E5)](https://apiko.app/ko/models/seedream-5.5?utm_source=github&utm_medium=badge&utm_campaign=awesome-seedream-5.5-prompts&utm_content=model_try)
[![Seedream 5.5 API docs](https://img.shields.io/badge/Seedream_5.5-API_docs-111111)](https://apiko.app/docs/api-manual/image-series/seedream-5.5/images?utm_source=github&utm_medium=badge&utm_campaign=awesome-seedream-5.5-prompts&utm_content=docs)

[![🇺🇸 English](https://img.shields.io/badge/%F0%9F%87%BA%F0%9F%87%B8_English-Default-4F46E5)](README.md)
[![🇨🇳 简体中文](https://img.shields.io/badge/%F0%9F%87%A8%F0%9F%87%B3_%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87-%E6%9F%A5%E7%9C%8B-4F46E5)](README_zh-CN.md)
[![🇹🇼 繁體中文](https://img.shields.io/badge/%F0%9F%87%B9%F0%9F%87%BC_%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87-%E6%9F%A5%E7%9C%8B-4F46E5)](README_zh-TW.md)
[![🇰🇷 한국어](https://img.shields.io/badge/%F0%9F%87%B0%F0%9F%87%B7_%ED%95%9C%EA%B5%AD%EC%96%B4-Current-111111)](README_ko.md)

</div>

# Awesome Seedream 5.5 프롬프트

<a id="introduction"></a>
## 🌟 소개

**Seedream 5.5 프롬프트: ByteDance Seed, BytePlus, 크리에이터 실사용 예시 75개와 결과 이미지. 사진, 포스터 글자, 투명 PNG, 캐릭터 일러스트까지.**

모든 Seedream 5.5 프롬프트에 모델이 만든 결과 이미지가 함께 있습니다. 그대로 복사하거나 플레이그라운드로 보내 세부만 바꿔 보세요.

검색과 필터는 [apiko.app/seedream-5-5-prompts](https://apiko.app/ko/seedream-5-5-prompts?utm_source=github&utm_medium=readme&utm_campaign=awesome-seedream-5.5-prompts&utm_content=intro).

> [!NOTE]
> 프롬프트는 작성자가 올린 원문 그대로라 대부분 영어입니다. 제목과 설명은 저희가 썼습니다. 모든 예시에 작성자와 원본 게시물 링크를 달았습니다.

<a id="quick-start"></a>
## 🚀 빠른 시작

**브라우저에서:** 모든 예시에 **APIKO에서 실행** 링크가 있습니다. [apiko.app](https://apiko.app/ko/seedream-5-5-prompts?utm_source=github&utm_medium=quickstart&utm_campaign=awesome-seedream-5.5-prompts&utm_content=browser)에서 해당 예시가 열리며, **사용**을 누르면 프롬프트가 Seedream 5.5 플레이그라운드에 채워집니다.

**API로:** [APIKO API 키](https://apiko.app/ko/dashboard/apikeys?utm_source=github&utm_medium=quickstart&utm_campaign=awesome-seedream-5.5-prompts&utm_content=api_key)를 만든 뒤 비동기 작업을 생성하고, 이미지가 완성될 때까지 상태를 조회합니다.

```bash
export APIKO_API_KEY="your_key_here"

TASK_ID=$(curl -s https://api.apiko.app/v1/images/generations \
  -H "Authorization: Bearer $APIKO_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "model": "seedream-5.5",
  "prompt": "A minimalist poster of a paper boat on a calm lake at sunrise, the title \"Morning\" in bold serif type.",
  "size": "16:9",
  "resolution": "1K",
  "async": true
}' | python3 -c 'import json,sys; print(json.load(sys.stdin)["id"])')

# When status is "completed", the image is at data[0].url (kept for 24 hours).
while :; do
  TASK=$(curl -s https://api.apiko.app/v1/tasks/$TASK_ID \
    -H "Authorization: Bearer $APIKO_API_KEY")
  printf '%s\n' "$TASK"
  printf '%s' "$TASK" | grep -qE '"status": *"(completed|failed)"|"error": *\{' && break
  sleep 5
done
```

엔드포인트: `POST https://api.apiko.app/v1/images/generations` (작업 생성) · `GET https://api.apiko.app/v1/tasks/{id}` (상태와 결과 조회)

<a id="how-to-write"></a>
## ✍️ Seedream 5.5 프롬프트 쓰는 법

이 페이지의 프롬프트에 반복해서 나오는 네 가지 구조.

- **카메라처럼 묘사하기** · `화면비 + 앵글 + 광원 + 필름이나 렌즈 + 남길 불완전함` — 실사 프롬프트는 화면(세로 3:4, 초광각, 25° 기울기), 빛(플래시, 창가 빛, 나트륨등), 원하는 그레인이나 노출 부족을 적습니다.
- **모든 글자에 따옴표** · `레이아웃 + "따옴표 속 원문" + 위계 + 다른 글자 금지` — 포스터, 라벨, 인포그래픽은 줄마다 따옴표로 묶고 위치를 정한 뒤 지어낸 글자를 금지합니다.
- **투명 배경은 문장과 설정 둘 다** · `대상 + 투명 배경 + 반투명할 부분` — 소스 프롬프트는 비울 곳, 반투명할 곳, 불투명할 곳을 나눠 적습니다. Background도 transparent로 설정하세요.
- **한 가지만 바꾸고 유지할 것을 나열** · `X를 … 로 변경 + A, B, C 그대로` — 편집 프롬프트는 바꿀 한 가지를 말한 뒤 움직이면 안 되는 요소를 나열합니다. 그래야 여러 번 고쳐도 손대지 않은 픽셀이 그대로 남습니다.

**예시에서 알 수 있는 것**

- **스냅은 한 줄이면 됩니다.** "폰으로 찍은, 아주 사실적인, 눈 내리는 베이징 후퉁" 같은 한 줄로 카메라 설정 없이도 실사 같은 거리 사진이 나왔습니다.
- **작은 중국어 글자도 읽힙니다.** 모르포나비 인포그래픽, 스토리보드, 밈 시트에 작은 중국어 라벨이 많습니다. 인쇄 전에는 글자마다 확인하세요.
- **그리드는 한 캐릭터를 유지합니다.** 턴어라운드 시트, 6컷 스토리보드, 3×3 밈 시트는 칸마다 같은 얼굴, 옷, 조명을 요구합니다.
- **참고 이미지가 스타일을 정합니다.** 털실 글자와 올빼미 매크로는 업로드한 이미지에서 질감과 구도를 가져옵니다. 참고 이미지가 필요한 카드에는 직접 이미지를 올리세요.

<a id="menu"></a>
## 📑 목차

- [• 사진](#photography) (33)
  - [밤 바의 흰 고양이, 플래시와 프로비아 필름](#photography-01)
  - [창가 빛 속 아기를 안고 쉬는 아빠](#photography-02)
  - [남유럽 골목의 레몬색 벽과 보라색 문](#photography-03)
  - [25도 기울어진 바람 부는 거리 스냅](#photography-04)
  - [여름 저녁 유럽 비스트로의 노부부](#photography-05)
  - [빗물 웅덩이에 비친 금빛 건물](#photography-06)
  - [지하철 승강장의 모션 블러 인파](#photography-07)
  - [초광각: 울타리 틈으로 보는 당나귀](#photography-08)
  - [수영장에서 seedream 글자를 이룬 물방울](#photography-09)
  - [옥상 체스 초저각, 거대한 킹 말](#photography-10)
  - [세 언어 간판이 있는 런던 밤거리 가게](#photography-11)
  - [눈물 맺힌 눈 매크로와 유리 위 작은 글자](#photography-12)
  - [블루아워에 그물을 깁는 노어부](#photography-13)
  - [90년대 소련 버스 옆 겨울 화보](#photography-14)
  - [지하철 에스컬레이터에서 돌아보는 인물](#photography-15)
  - [폰 스냅: 눈 내린 베이징 후퉁](#photography-16)
  - [폰 스냅: 베이징 외곽의 제설 미화원](#photography-17)
  - [폰 스냅: 눈 내린 톈진 하이허 강변](#photography-18)
  - [60분간 녹는 얼음 속 데이지 6컷](#photography-19)
  - [인물·제품·배경을 합친 스마트폰 UGC 컷](#photography-20)
  - [서울 심야 편의점 앞 컵라면 먹다 웃는 두 친구](#photography-21)
  - [가죽 소파에서 올리브색 스웨터를 입고 고양이를 안은 여성](#photography-22)
  - [안개 낀 밤거리에서 회색 페르시안 고양이를 안은 주근깨 여성](#photography-23)
  - [청록색 벽 앞 창가 빛에서 찍은 스마트폰 셀피](#photography-24)
  - [노을 지는 해변에서 서로를 안아 올리는 커플, 아나모픽 50mm](#photography-25)
  - [어두운 방에서 얼굴을 마주 댄 남녀 클로즈업, 림 라이트](#photography-26)
  - [해변 나무 그늘에서 밀짚모자를 쓰고 쉬는 여행 스냅](#photography-27)
  - [빈티지 CCD 느낌의 유럽 구시가지 돌길 저녁 스냅](#photography-28)
  - [흐린 시골 비포장도로의 낡은 파란 픽업트럭에 기댄 여성 화보](#photography-29)
  - [역광 속 화려한 보헤미안 재킷과 비즈 귀걸이 야외 화보](#photography-30)
  - [안뜰 카메라 위치 및 구도 비교 사진](#photography-31)
  - [토성 고리 위 우주복 헬멧 너머의 키스](#photography-32)
  - [이미 지나가 버린 내일의 사진](#photography-33)
- [• 글자, 포스터, 디자인](#text-design) (11)
  - [문학 특집 신문 셰익스피어 크로니클](#text-design-01)
  - [거리 인쇄 주제의 그라피티 콜라주 포스터](#text-design-02)
  - [인포그래픽 포스터 From Seed to Salad](#text-design-03)
  - [중영 이중 언어 모르포나비 인포그래픽](#text-design-04)
  - [작은 글자가 빼곡한 잡지 표지](#text-design-05)
  - [작은 글자가 있는 세럼 패키지 목업](#text-design-06)
  - [스위스 스타일 공연 포스터 Night Signal](#text-design-07)
  - [가상의 심해 장어 도감 페이지](#text-design-08)
  - [화면 녹화 앱 아이콘 10가지 스타일](#text-design-09)
  - [숏드라마 표지 '13층': 어두운 복도](#text-design-10)
  - [부푼 풍선 3D 글자 '夯爆了'](#text-design-11)
- [• 투명 PNG와 편집](#transparent-assets) (14)
  - [달리는 소녀, 프레임마다 투명 레이어](#transparent-assets-01)
  - [투명 배경의 만화 스티커 두 세트](#transparent-assets-02)
  - [파란 털실로 감은 Seedream 5.5 글자](#transparent-assets-03)
  - [봉제 캐릭터 넷, 각각 투명 PNG](#transparent-assets-04)
  - [편집: 분홍 풍선껌 불기, 나머지 유지](#transparent-assets-05)
  - [음악 플레이어 UI가 있는 크리스마스 아크릴 스탠드](#transparent-assets-06)
  - [두 사진에서 스티커를 뽑아 투명 시트로](#transparent-assets-07)
  - [반투명 유리 해파리 램프](#transparent-assets-08)
  - [호박색 향수병 투명 소스](#transparent-assets-09)
  - [전신 스트리트웨어 누끼 소스](#transparent-assets-10)
  - [반투명 아크릴판을 든 손](#transparent-assets-11)
  - [오버레이용 크롬 리본 로고](#transparent-assets-12)
  - [그림자 없는 깔끔한 투명 PNG 누끼 에셋](#transparent-assets-13)
  - [보석 나비 빛 입자 애니메이션 보정](#transparent-assets-14)
- [• 일러스트와 캐릭터](#illustration-characters) (17)
  - [과슈 그림책: 구름바다 글라이더 공방](#illustration-characters-01)
  - [블루베리 캐릭터 보드 BERRY CLUB](#illustration-characters-02)
  - [무지개 우산을 든 페이퍼 퀼링 무용수](#illustration-characters-03)
  - [한푸 차림 여의사 턴어라운드 시트](#illustration-characters-04)
  - [컬러 팔레트가 있는 애니 캐릭터 카드](#illustration-characters-05)
  - [샷 크기를 적은 6컷 스토리보드](#illustration-characters-06)
  - [같은 시각 마을 안팎 2컷](#illustration-characters-07)
  - [고래꼬리 소녀 3×3 밈 시트](#illustration-characters-08)
  - [펠트 질감 고래꼬리 소녀 피규어](#illustration-characters-09)
  - [석조 왕좌에 기댄 중년 기사 3D 캐릭터 시트](#illustration-characters-10)
  - [사탕 세계 속 무지개빛 외계인과 젤리 생물들](#illustration-characters-11)
  - [스톱모션 스타일의 보름달 뜬 가을 숲과 가면올빼미](#illustration-characters-12)
  - [줄무늬 목도리를 두르고 빛나는 버섯 동굴을 지나는 카피바라](#illustration-characters-13)
  - [유리구슬 꽃과 올빼미 가족이 있는 믹스미디어 밤숲](#illustration-characters-14)
  - [어둠 속 괴물 떼와 맞선 참고 캐릭터의 시네마틱 와이드 컷](#illustration-characters-15)
  - [안경을 쓴 축제 분위기의 점묘화 해파리 캐리커처](#illustration-characters-16)
  - [과슈 화풍의 몽골 소녀 궁수 전신 캐릭터 디자인](#illustration-characters-17)
- [❓ 자주 묻는 질문](#faq)
- [🔗 관련 링크](#related)

<a id="photography"></a>
## • 사진

> 거리, 다큐, 인물, 폰 스냅으로 빛과 피부, 재질을 봅니다. · 33개

<a id="photography-01"></a>
### 1. 밤 바의 흰 고양이, 플래시와 프로비아 필름

작성자 [@ByteDance Seed](https://seed.bytedance.com/en/seedream5_5) · 3:2 · **[▶ APIKO에서 실행](https://apiko.app/ko/seedream-5-5-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-seedream-5.5-prompts&utm_content=photography-01#photography-01)** · [원본 게시물](https://seed.bytedance.com/en/seedream5_5)

<a href="https://apiko.app/ko/seedream-5-5-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-seedream-5.5-prompts&utm_content=photography-01#photography-01"><img src="https://media.apiko.app/prompts/seedream-5-5-prompts/photography-01.webp" width="480" alt="밤 바의 흰 고양이, 플래시와 프로비아 필름 – Seedream 5.5"></a>

**프롬프트:**

```text
A white cat sits elegantly among bottles and glasses in a bar at night. Shoot from a low angle with a tilted composition, using flash, Fujifilm Provia colors and film grain. Capture dappled light, bright highlights and crisp detail for a vintage photographic feel.
```

<a id="photography-02"></a>
### 2. 창가 빛 속 아기를 안고 쉬는 아빠

작성자 [@ByteDance Seed](https://seed.bytedance.com/en/seedream5_5) · 16:9 · **[▶ APIKO에서 실행](https://apiko.app/ko/seedream-5-5-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-seedream-5.5-prompts&utm_content=photography-02#photography-02)** · [원본 게시물](https://seed.bytedance.com/en/seedream5_5)

<a href="https://apiko.app/ko/seedream-5-5-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-seedream-5.5-prompts&utm_content=photography-02#photography-02"><img src="https://media.apiko.app/prompts/seedream-5-5-prompts/photography-02.webp" width="480" alt="창가 빛 속 아기를 안고 쉬는 아빠 – Seedream 5.5"></a>

**프롬프트:**

```text
A warm documentary photograph of a young father reclining on a dark purple-gray fabric sofa, holding a sleeping baby. Cream knitted cushions and a mustard-yellow blanket show soft, tactile fabric textures. Warm golden daylight enters through a window on the right. Relaxed poses, natural skin tones, gentle shadows and film grain capture a quiet, intimate afternoon.
```

<a id="photography-03"></a>
### 3. 남유럽 골목의 레몬색 벽과 보라색 문

작성자 [@ByteDance Seed](https://seed.bytedance.com/en/seedream5_5) · 3:4 · **[▶ APIKO에서 실행](https://apiko.app/ko/seedream-5-5-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-seedream-5.5-prompts&utm_content=photography-03#photography-03)** · [원본 게시물](https://seed.bytedance.com/en/seedream5_5)

<a href="https://apiko.app/ko/seedream-5-5-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-seedream-5.5-prompts&utm_content=photography-03#photography-03"><img src="https://media.apiko.app/prompts/seedream-5-5-prompts/photography-03.webp" width="320" alt="남유럽 골목의 레몬색 벽과 보라색 문 – Seedream 5.5"></a>

**프롬프트:**

```text
A vertical 3:4 street photograph of a southern European corner. A lemon-yellow limewashed wall, an old deep-purple wooden door and hanging royal-purple linen form a bold geometric composition. Golden flowers fill a weathered metal bucket at the lower right. Strong afternoon sunlight casts crisp shadows, revealing textured plaster, fabric folds, rust and layered petals in vivid complementary purple and yellow.
```

<a id="photography-04"></a>
### 4. 25도 기울어진 바람 부는 거리 스냅

작성자 [@ByteDance Seed](https://seed.bytedance.com/en/seedream5_5) · 16:9 · **[▶ APIKO에서 실행](https://apiko.app/ko/seedream-5-5-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-seedream-5.5-prompts&utm_content=photography-04#photography-04)** · [원본 게시물](https://seed.bytedance.com/en/seedream5_5)

<a href="https://apiko.app/ko/seedream-5-5-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-seedream-5.5-prompts&utm_content=photography-04#photography-04"><img src="https://media.apiko.app/prompts/seedream-5-5-prompts/photography-04.webp" width="480" alt="25도 기울어진 바람 부는 거리 스냅 – Seedream 5.5"></a>

**프롬프트:**

```text
A candid horizontal street photograph of a long-haired woman in a burgundy top and light brown jacket looking down at her phone. Strong wind sweeps her hair across her sunglasses and face. The entire frame tilts about 25 degrees clockwise, with consistent perspective across the figure, buildings, lamppost and pavement. Natural clothing folds, hurried framing and asymmetric cropping create an unposed everyday moment.
```

<a id="photography-05"></a>
### 5. 여름 저녁 유럽 비스트로의 노부부

작성자 [@ByteDance Seed](https://seed.bytedance.com/en/seedream5_5) · 16:9 · **[▶ APIKO에서 실행](https://apiko.app/ko/seedream-5-5-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-seedream-5.5-prompts&utm_content=photography-05#photography-05)** · [원본 게시물](https://seed.bytedance.com/en/seedream5_5)

<a href="https://apiko.app/ko/seedream-5-5-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-seedream-5.5-prompts&utm_content=photography-05#photography-05"><img src="https://media.apiko.app/prompts/seedream-5-5-prompts/photography-05.webp" width="480" alt="여름 저녁 유럽 비스트로의 노부부 – Seedream 5.5"></a>

**프롬프트:**

```text
A candid horizontal snapshot inside a neighborhood bistro in Europe on a summer evening. Two older diners eat naturally at a table covered with cream linen, unaware of the camera. Glasses, cutlery, breadcrumbs and worn wooden furniture show everyday use. Warm pendant lights mix with traces of cool evening light. Slight underexposure, subtle high-ISO grain and foreground occlusion create an intimate, spontaneous atmosphere.
```

<a id="photography-06"></a>
### 6. 빗물 웅덩이에 비친 금빛 건물

작성자 [@ByteDance Seed](https://seed.bytedance.com/en/seedream5_5) · 3:4 · **[▶ APIKO에서 실행](https://apiko.app/ko/seedream-5-5-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-seedream-5.5-prompts&utm_content=photography-06#photography-06)** · [원본 게시물](https://seed.bytedance.com/en/seedream5_5)

<a href="https://apiko.app/ko/seedream-5-5-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-seedream-5.5-prompts&utm_content=photography-06#photography-06"><img src="https://media.apiko.app/prompts/seedream-5-5-prompts/photography-06.webp" width="320" alt="빗물 웅덩이에 비친 금빛 건물 – Seedream 5.5"></a>

**프롬프트:**

```text
A vertical 3:4 street photograph after rain, taken from a low angle looking down at wet paving stones and irregular puddles. Reflections of an old building’s golden carvings, window frames and colonnades are fragmented by exposed stones, puddle edges and ripples. Warm golden light contrasts with deep-blue reflections, preserving worn joints and wet surface textures. No full building, people or vehicles appear.
```

<a id="photography-07"></a>
### 7. 지하철 승강장의 모션 블러 인파

작성자 [@ByteDance Seed](https://seed.bytedance.com/en/seedream5_5) · 3:2 · **[▶ APIKO에서 실행](https://apiko.app/ko/seedream-5-5-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-seedream-5.5-prompts&utm_content=photography-07#photography-07)** · [원본 게시물](https://seed.bytedance.com/en/seedream5_5)

<a href="https://apiko.app/ko/seedream-5-5-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-seedream-5.5-prompts&utm_content=photography-07#photography-07"><img src="https://media.apiko.app/prompts/seedream-5-5-prompts/photography-07.webp" width="480" alt="지하철 승강장의 모션 블러 인파 – Seedream 5.5"></a>

**프롬프트:**

```text
Photograph a busy modern city subway platform filled with Asian commuters walking briskly in orderly flows. Use central perspective, with the platform, yellow safety lines and overhead lights receding into the distance. Combine motion blur, soft diffuse light and a subtle glow while retaining highlight and shadow detail to convey the energy of urban life.
```

<a id="photography-08"></a>
### 8. 초광각: 울타리 틈으로 보는 당나귀

작성자 [@ByteDance Seed](https://seed.bytedance.com/en/seedream5_5) · 16:9 · **[▶ APIKO에서 실행](https://apiko.app/ko/seedream-5-5-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-seedream-5.5-prompts&utm_content=photography-08#photography-08)** · [원본 게시물](https://seed.bytedance.com/en/seedream5_5)

<a href="https://apiko.app/ko/seedream-5-5-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-seedream-5.5-prompts&utm_content=photography-08#photography-08"><img src="https://media.apiko.app/prompts/seedream-5-5-prompts/photography-08.webp" width="480" alt="초광각: 울타리 틈으로 보는 당나귀 – Seedream 5.5"></a>

**프롬프트:**

```text
A horizontal ultra-wide-angle photograph of a curious gray-brown donkey peering through a vertical gap in a weathered wooden fence. Its broad muzzle nearly touches the lens, while its eyes and long ears recede in exaggerated close-up perspective. Focus on the muzzle’s fine hair, whiskers and skin texture, with softly blurred fence boards, blue sky and grass beyond. Natural daylight creates a playful candid moment.
```

<a id="photography-09"></a>
### 9. 수영장에서 seedream 글자를 이룬 물방울

작성자 [@ByteDance Seed](https://seed.bytedance.com/en/seedream5_5) · 2:3 · **[▶ APIKO에서 실행](https://apiko.app/ko/seedream-5-5-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-seedream-5.5-prompts&utm_content=photography-09#photography-09)** · [원본 게시물](https://seed.bytedance.com/en/seedream5_5)

<a href="https://apiko.app/ko/seedream-5-5-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-seedream-5.5-prompts&utm_content=photography-09#photography-09"><img src="https://media.apiko.app/prompts/seedream-5-5-prompts/photography-09.webp" width="320" alt="수영장에서 seedream 글자를 이룬 물방울 – Seedream 5.5"></a>

**프롬프트:**

```text
A hand lifts a string of water droplets from a miniature swimming pool. The droplets spell “seedream” vertically. Surreal summer photography with vivid colors and a film-like texture.
```

<a id="photography-10"></a>
### 10. 옥상 체스 초저각, 거대한 킹 말

작성자 [@MayorKingAI](https://x.com/MayorKingAI) · 4:5 · **[▶ APIKO에서 실행](https://apiko.app/ko/seedream-5-5-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-seedream-5.5-prompts&utm_content=photography-10#photography-10)** · [원본 게시물](https://x.com/MayorKingAI/status/2120198834508955990)

<a href="https://apiko.app/ko/seedream-5-5-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-seedream-5.5-prompts&utm_content=photography-10#photography-10"><img src="https://media.apiko.app/prompts/seedream-5-5-prompts/photography-10.webp" width="320" alt="옥상 체스 초저각, 거대한 킹 말 – Seedream 5.5"></a>

**프롬프트:**

```text
An ultra-realistic high-fashion editorial photograph of a striking 28-year-old Japanese man with sharp facial features, a defined jawline, slightly messy medium-length black hair and narrow rectangular black sunglasses, sitting confidently on a rooftop terrace while playing chess.

He wears an oversized luxurious emerald-green faux-fur coat over a black silk shirt, tailored black trousers and a subtle silver chain necklace. His expression is calm, confident and slightly intimidating, looking directly toward the camera.

Camera composition: An extreme low-angle shot taken from the very edge of a chessboard, with the camera positioned only a few centimeters above the board's surface. The black-and-white chessboard dominates the entire bottom third of the frame, its squares appearing exceptionally large in the foreground and rapidly shrinking toward the seated man.

The man is centered in the composition, visible from approximately the knees upward, leaning slightly forward. His right arm extends directly toward the camera, with his hand dramatically enlarged by perspective. He is gripping the top of a polished ivory wooden king chess piece between his thumb and index finger, moving it toward an empty square near the camera. The king is dramatically oversized in the immediate foreground due to the wide-angle perspective, while the remaining chess pieces appear progressively smaller toward the background.

His other hand rests naturally near his knee. The chess pieces are physically accurate and positioned naturally on the board, with realistic contact shadows and detailed polished wooden surfaces.

Environment: An open urban rooftop with subtle concrete architectural details, low surrounding rooftops and an enormous vivid cyan-blue sky with a few soft, scattered white clouds. The bright sky occupies the upper half of the composition, creating strong visual contrast against the emerald-green coat.

Photography: Shot on a Sony A1 II with a 20mm wide-angle lens, camera placed at chessboard level, f/8, ISO 100, 1/1000s. Deep environmental perspective, exaggerated foreground scale, realistic optical distortion, crisp textures across the chessboard and subject. Bright natural midday sunlight, accurate skin tones, natural facial asymmetry, individual hair strands, detailed fabric and fur fibers, subtle imperfections and physically realistic shadows.

Authentic luxury fashion campaign photography, bold editorial framing, natural photographic color grading, exceptionally realistic skin texture, no artificial skin smoothing, no CGI appearance, no illustration, no plastic textures, no excessive cinematic effects.
```

<a id="photography-11"></a>
### 11. 세 언어 간판이 있는 런던 밤거리 가게

작성자 [@Dheepanratnam](https://x.com/Dheepanratnam) · 16:9 · **[▶ APIKO에서 실행](https://apiko.app/ko/seedream-5-5-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-seedream-5.5-prompts&utm_content=photography-11#photography-11)** · [원본 게시물](https://x.com/Dheepanratnam/status/2119767938173387065)

<a href="https://apiko.app/ko/seedream-5-5-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-seedream-5.5-prompts&utm_content=photography-11#photography-11"><img src="https://media.apiko.app/prompts/seedream-5-5-prompts/photography-11.webp" width="480" alt="세 언어 간판이 있는 런던 밤거리 가게 – Seedream 5.5"></a>

**프롬프트:**

```text
Photorealistic street scene in a multicultural London neighbourhood at night. A shopfront sign reads exactly “OPEN LATE” in English, with a smaller hanging sign reading exactly “欢迎光临” in simplified Chinese and another small poster reading exactly “Bienvenue” in French. Realistic neon glow, legible typography, correct character shapes, no duplicated letters, no warped glyphs, natural perspective on the signs, cinematic night photography, wet pavement reflections, no extra invented text.
```

<a id="photography-12"></a>
### 12. 눈물 맺힌 눈 매크로와 유리 위 작은 글자

작성자 [@Yuziyyaa](https://x.com/Yuziyyaa) · 1:1 · **[▶ APIKO에서 실행](https://apiko.app/ko/seedream-5-5-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-seedream-5.5-prompts&utm_content=photography-12#photography-12)** · [원본 게시물](https://x.com/Yuziyyaa/status/2119799602580955179)

<a href="https://apiko.app/ko/seedream-5-5-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-seedream-5.5-prompts&utm_content=photography-12#photography-12"><img src="https://media.apiko.app/prompts/seedream-5-5-prompts/photography-12.webp" width="480" alt="눈물 맺힌 눈 매크로와 유리 위 작은 글자 – Seedream 5.5"></a>

**프롬프트:**

```text
电影感极致特写，年轻女性的一只眼睛占据画面中心，下眼睑挂着一颗即将落下的泪珠，泪珠有真实折射、内部高光和边缘表面张力。虹膜呈深棕色纤维纹理，瞳孔因光线略微放大，睫毛湿润粘连且根根可辨。几缕深色湿润发丝从上方垂落横过眼睛，发丝边缘被逆光打透呈金边，每根有独立厚度与细微毛躁。皮肤可见毛孔、绒毛与自然油光差异。画面右下角有一小片透明玻璃片，玻璃上印有清晰小字“Seedream 5.5”和中文“百轮测试”，字体无崩坏。光线为戏剧性侧光+冷暖对比（面部偏暖，阴影偏冷蓝），泪珠与玻璃同时反射高光。85mm微距，浅景深，背景深蓝黑色调，超写实摄影，皮肤与液体有真实物理质感，无CG感。
```

<a id="photography-13"></a>
### 13. 블루아워에 그물을 깁는 노어부

작성자 [@ahmetmertugrul](https://x.com/ahmetmertugrul) · 16:9 · **[▶ APIKO에서 실행](https://apiko.app/ko/seedream-5-5-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-seedream-5.5-prompts&utm_content=photography-13#photography-13)** · [원본 게시물](https://x.com/ahmetmertugrul/status/2119922071916757233)

<a href="https://apiko.app/ko/seedream-5-5-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-seedream-5.5-prompts&utm_content=photography-13#photography-13"><img src="https://media.apiko.app/prompts/seedream-5-5-prompts/photography-13.webp" width="480" alt="블루아워에 그물을 깁는 노어부 – Seedream 5.5"></a>

**프롬프트:**

```text
Candid documentary photo, 85mm lens, f/2. An elderly fisherman in his seventies mending a tangled orange net on a wooden dock at blue hour. Mixed lighting: cold blue ambient sky from the left, a single warm sodium-vapor streetlamp from behind creating a rim light on his white stubble and the loose net fibers. Visible pores, deep wrinkles, sun spots, slightly chapped lips, a small healed scar on his knuckle. Wet wooden planks with puddles reflecting the lamp. Light drizzle visible only in the backlight. No beauty retouching, natural film grain, slight underexposure in the shadows.
```

<a id="photography-14"></a>
### 14. 90년대 소련 버스 옆 겨울 화보

작성자 [@ZaraIrahh](https://x.com/ZaraIrahh) · 2:3 · **[▶ APIKO에서 실행](https://apiko.app/ko/seedream-5-5-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-seedream-5.5-prompts&utm_content=photography-14#photography-14)** · [원본 게시물](https://x.com/ZaraIrahh/status/2120161811571912709)

<a href="https://apiko.app/ko/seedream-5-5-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-seedream-5.5-prompts&utm_content=photography-14#photography-14"><img src="https://media.apiko.app/prompts/seedream-5-5-prompts/photography-14.webp" width="320" alt="90년대 소련 버스 옆 겨울 화보 – Seedream 5.5"></a>

**프롬프트:**

```text
Photorealistic fashion editorial with the atmosphere of a winter morning in the early 1990s, in a Soviet-era residential neighborhood. A beautiful adult brunette woman with delicate facial features stands beside the open folding doors of an aged cream-and-red Soviet LiAZ-677 city bus. She holds a small bouquet of dried wildflowers wrapped in vintage brown kraft paper, gently gripping it with both hands in front of her thighs.

She wears an oversized charcoal wool coat, a soft ivory knitted scarf, a dark burgundy ribbed sweater, straight dark trousers and black leather winter boots. Loose dark brown hair falls naturally around her face, a few strands lifted by the freezing wind. Flushed cheeks, minimal makeup, thoughtful expression, looking slightly past the camera, shoulders gently raised against the cold.

Snow-covered pavement, compacted gray snow beside the bus wheels, frosted windows with condensation, faded red paint, weathered metal. Blurred Soviet apartment blocks and a modest bus shelter in the distance. Fine snowflakes in the air, visible breath. The delicate dried flowers add a subtle warm color accent against the muted winter surroundings.

Three-quarter portrait framed from the knees up, eye-level camera, woman placed off-center, the bus filling one side of the composition. Cold overcast daylight with direct on-camera flash, crisp face, deep background, subtle analog film grain, restrained colors, candid 1990s street photography combined with luxury fashion editorial. Real skin texture, tactile wool, believable hands and bouquet construction, shot on a 50mm lens --ar 3:4 --style raw --s 150 --no modern cars smartphones logos text watermark
```

<a id="photography-15"></a>
### 15. 지하철 에스컬레이터에서 돌아보는 인물

작성자 [@johnAGI168](https://x.com/johnAGI168) · 3:4 · **[▶ APIKO에서 실행](https://apiko.app/ko/seedream-5-5-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-seedream-5.5-prompts&utm_content=photography-15#photography-15)** · [원본 게시물](https://x.com/johnAGI168/status/2120363733713039575)

<a href="https://apiko.app/ko/seedream-5-5-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-seedream-5.5-prompts&utm_content=photography-15#photography-15"><img src="https://media.apiko.app/prompts/seedream-5-5-prompts/photography-15.webp" width="320" alt="지하철 에스컬레이터에서 돌아보는 인물 – Seedream 5.5"></a>

**프롬프트:**

```text
A cinematic vertical 35mm photograph captured at eye level — an evocative over-the-shoulder medium portrait of a stunning young East Asian woman looking back toward the camera while riding a dimly lit subway escalator.

She possesses delicate, melancholic beauty with expressive dark eyes and natural lips, casting an enigmatic glance over her shoulder. Her long, layered jet-black hair blows freely in the underground draft, with loose strands sweeping across her cheeks and face with realistic kinetic motion. She wears a minimalist black spaghetti-strap slip top that reveals elegant collarbones and bare shoulders.

The setting is a vintage metro tunnel with escalator railings receding into deep perspective. Overhead linear fluorescent lights glow with a soft amber-green halation bloom, while the distant terminal melts into colorful circular bokeh of red, cyan, and warm white, creating a moody, nostalgic urban atmosphere reminiscent of 90s cinema.

Shot on a fast 50mm vintage prime at f/1.4 with soft diffusion filtration and authentic 35mm film grain in an M1 cinematic narrative register. Genuine human skin with fine pores, biological warmth, realistic wind dynamics on hair, and rich color-negative film roll-off — cinematic frame, strictly no CGI, no 3D render, no plastic skin, no artificial smoothing.
```

<a id="photography-16"></a>
### 16. 폰 스냅: 눈 내린 베이징 후퉁

작성자 [@vista8](https://x.com/vista8) · 3:2 · **[▶ APIKO에서 실행](https://apiko.app/ko/seedream-5-5-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-seedream-5.5-prompts&utm_content=photography-16#photography-16)** · [원본 게시물](https://x.com/vista8/status/2120085580264714732)

<a href="https://apiko.app/ko/seedream-5-5-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-seedream-5.5-prompts&utm_content=photography-16#photography-16"><img src="https://media.apiko.app/prompts/seedream-5-5-prompts/photography-16.webp" width="480" alt="폰 스냅: 눈 내린 베이징 후퉁 – Seedream 5.5"></a>

**프롬프트:**

```text
手机随手拍，超真实，北京一个胡同，下雪了
```

<a id="photography-17"></a>
### 17. 폰 스냅: 베이징 외곽의 제설 미화원

작성자 [@vista8](https://x.com/vista8) · 3:2 · **[▶ APIKO에서 실행](https://apiko.app/ko/seedream-5-5-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-seedream-5.5-prompts&utm_content=photography-17#photography-17)** · [원본 게시물](https://x.com/vista8/status/2120085580264714732)

<a href="https://apiko.app/ko/seedream-5-5-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-seedream-5.5-prompts&utm_content=photography-17#photography-17"><img src="https://media.apiko.app/prompts/seedream-5-5-prompts/photography-17.webp" width="480" alt="폰 스냅: 베이징 외곽의 제설 미화원 – Seedream 5.5"></a>

**프롬프트:**

```text
手机随手拍，北京五环外，环卫工人在扫雪，超真实
```

<a id="photography-18"></a>
### 18. 폰 스냅: 눈 내린 톈진 하이허 강변

작성자 [@vista8](https://x.com/vista8) · 3:2 · **[▶ APIKO에서 실행](https://apiko.app/ko/seedream-5-5-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-seedream-5.5-prompts&utm_content=photography-18#photography-18)** · [원본 게시물](https://x.com/vista8/status/2120085580264714732)

<a href="https://apiko.app/ko/seedream-5-5-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-seedream-5.5-prompts&utm_content=photography-18#photography-18"><img src="https://media.apiko.app/prompts/seedream-5-5-prompts/photography-18.webp" width="480" alt="폰 스냅: 눈 내린 톈진 하이허 강변 – Seedream 5.5"></a>

**프롬프트:**

```text
手机随手拍，超真实，天津海河边，下雪了
```

<a id="photography-19"></a>
### 19. 60분간 녹는 얼음 속 데이지 6컷

작성자 [@oran_ge](https://x.com/oran_ge) · 1:1 · **[▶ APIKO에서 실행](https://apiko.app/ko/seedream-5-5-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-seedream-5.5-prompts&utm_content=photography-19#photography-19)** · [원본 게시물](https://x.com/oran_ge/status/2120037929615503812)

<a href="https://apiko.app/ko/seedream-5-5-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-seedream-5.5-prompts&utm_content=photography-19#photography-19"><img src="https://media.apiko.app/prompts/seedream-5-5-prompts/photography-19.webp" width="480" alt="60분간 녹는 얼음 속 데이지 6컷 – Seedream 5.5"></a>

**프롬프트:**

```text
2×3 六格，同一机位。一块方冰里冻着一朵小雏菊，放在白瓷盘上，背景深灰蓝。六格依次是 0、5、10、20、40、60 分钟：冰从完整方块，到边缘化开、体积变薄，最后只剩一摊水，雏菊一直在原来的位置。每格底部标分钟数。冷调柔光，冰要通透，能看见花被冻在里面的折射。
```

<a id="photography-20"></a>
### 20. 인물·제품·배경을 합친 스마트폰 UGC 컷

작성자 [@simonecanciello](https://x.com/simonecanciello) · 9:16 · **[▶ APIKO에서 실행](https://apiko.app/ko/seedream-5-5-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-seedream-5.5-prompts&utm_content=photography-20#photography-20)** · [원본 게시물](https://x.com/simonecanciello/status/2122379633723068525)

<table>
<tr><td align="center"><a href="https://apiko.app/ko/seedream-5-5-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-seedream-5.5-prompts&utm_content=photography-20#photography-20"><img src="https://media.apiko.app/prompts/seedream-5-5-prompts/photography-20.webp" width="260" alt="인물·제품·배경을 합친 스마트폰 UGC 컷 – Seedream 5.5 1"></a></td><td align="center"><a href="https://apiko.app/ko/seedream-5-5-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-seedream-5.5-prompts&utm_content=photography-20#photography-20"><img src="https://media.apiko.app/prompts/seedream-5-5-prompts/photography-20-2.webp" width="260" alt="인물·제품·배경을 합친 스마트폰 UGC 컷 – Seedream 5.5 2"></a></td></tr>
</table>

> 📎 이 예시는 참조 이미지를 직접 올려야 합니다.

**프롬프트:**

```text
Create a photorealistic vertical 9:16 smartphone photo using the three references.

Use {image1} as the character sheet. Preserve the person’s exact identity, facial features, skin tone, body proportions, hairstyle, makeup, and outfit. Match all visible details, including jewelry, piercings, and tattoos. Keep any areas shown without accessories in the character sheet bare wherever the featured product does not sit.

Use {image2} as the featured product. Match its shape, proportions, colors, materials, and visible branding. Have the person wear, hold, or use it as intended. Keep the product clearly recognizable and give it realistic scale, contact shadows, and reflections.

Use {image3} as the background. Preserve its layout, perspective, objects, and lighting. Position the person naturally within the scene and match the direction, softness, and color of the existing light on both the person and the product.

Use a relaxed pose, a natural expression, realistic skin texture, and subtle smartphone grain. Frame the shot so the person, product, and setting are all recognizable. Make it feel like a casual photo taken on location.”

stop paying $1k for UGC photos.
```

<a id="photography-21"></a>
### 21. 서울 심야 편의점 앞 컵라면 먹다 웃는 두 친구

작성자 [@anjmaxx](https://x.com/anjmaxx) · 16:9 · **[▶ APIKO에서 실행](https://apiko.app/ko/seedream-5-5-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-seedream-5.5-prompts&utm_content=photography-21#photography-21)** · [원본 게시물](https://x.com/anjmaxx/status/2123691253896523931)

<a href="https://apiko.app/ko/seedream-5-5-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-seedream-5.5-prompts&utm_content=photography-21#photography-21"><img src="https://media.apiko.app/prompts/seedream-5-5-prompts/photography-21.webp" width="480" alt="서울 심야 편의점 앞 컵라면 먹다 웃는 두 친구 – Seedream 5.5"></a>

**프롬프트:**

```text
a gently low-angle medium-wide cinema still captures two Korean women, about 21 years old, sitting at a small white folding table under the awning outside a clean, brightly lit convenience store on a quiet, hillside Seoul street at midnight. The camera is precisely set at seated eye-height (1.1 metres), locking the Canon K-35 35mm lens at T2. Both friends have a relaxed, authentic body language: the foreground woman is doubled over with laughter, eyes glistening, forehead nearly touching the table, while slapping the surface with one hand, her oversized grey hoodie and baggy light-wash jeans bunching at her knees, her slightly askew black bucket hat letting a few stray hairs escape. The other young woman, clad in a cropped cream cardigan over a white tee, short brown plaid skirt, cream leg warmers, and black Mary Janes, sits upright with a perfectly deadpan expression, mid-story and chopsticks raised to punctuate her point, one eyebrow arched for emphasis. Between them stand two steaming cups of instant ramyeon, two yellow banana milk bottles each with straws, and an open packet of crackers, steam rising and catching the shop's glow. Behind is a softly defocused glass storefront with clean bright lighting and neat shelves; to the right of frame, the quiet street drops steeply to a luminous scattering of city night lights below. The store's cool white light floods the rear as a broad backlight, outlining hair and making the rising steam glow, while a warm amber streetlamp from the left serves as a gentle key light, painting deep but readable shadows. The dominant color palette is bold blue-black and shop white, with 30% amber from the streetlight and a focused 10% butter yellow accent in the banana-milk bottles. Shot on ARRI ALEXA 35 with Tiffen Black Pro-Mist, the frame is finely layered, rich and premium in mood, expertly balanced in foreground, midground, and negative space, with natural skin texture, deep analog film grain, light halation, and a slight edge softness from the vintage lens. The overall cinematic mood is luminous, tender, and intimate.
```

<a id="photography-22"></a>
### 22. 가죽 소파에서 올리브색 스웨터를 입고 고양이를 안은 여성

작성자 [@harboriis](https://x.com/harboriis) · 1:1 · **[▶ APIKO에서 실행](https://apiko.app/ko/seedream-5-5-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-seedream-5.5-prompts&utm_content=photography-22#photography-22)** · [원본 게시물](https://x.com/harboriis/status/2125602367051796771)

<table>
<tr><td align="center"><a href="https://apiko.app/ko/seedream-5-5-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-seedream-5.5-prompts&utm_content=photography-22#photography-22"><img src="https://media.apiko.app/prompts/seedream-5-5-prompts/photography-22.webp" width="260" alt="가죽 소파에서 올리브색 스웨터를 입고 고양이를 안은 여성 – Seedream 5.5 1"></a></td><td align="center"><a href="https://apiko.app/ko/seedream-5-5-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-seedream-5.5-prompts&utm_content=photography-22#photography-22"><img src="https://media.apiko.app/prompts/seedream-5-5-prompts/photography-22-2.webp" width="260" alt="가죽 소파에서 올리브색 스웨터를 입고 고양이를 안은 여성 – Seedream 5.5 2"></a></td></tr>
</table>

**프롬프트:**

```text
Create an ultra-realistic candid vintage film photograph, vertical 9:16 composition.

A beautiful young woman with a short, naturally messy dark brown bob haircut, soft bangs, fair skin, delicate facial features, and a warm genuine smile is sitting comfortably on a vintage brown leather sofa in a cozy living room.

She is wearing an oversized olive-green chunky knitted turtleneck sweater with long sleeves. She is gently holding a fluffy brown tabby cat in her lap with both arms. The cat is relaxed and looking directly toward the camera with a slightly sleepy expression.

The woman has her eyes gently closed and is smiling naturally, showing her teeth. Her posture is relaxed and comfortable, creating a genuine heartwarming moment between her and her cat.

The room has a lived-in vintage atmosphere. A warm glowing table lamp sits on a wooden side table in the background. Behind her are wooden cabinets, houseplants, books, and soft household details. Another person is faintly visible sitting in the background, out of focus.

In the foreground, a wooden coffee table holds a partially visible aluminum drink can, a transparent glass, and vintage magazines.

Photography style: authentic 35mm analog film photography, nostalgic 1990s home photography, warm amber tones, soft tungsten lighting, natural film grain, slightly faded colors, gentle atmospheric haze, realistic skin texture, imperfect candid framing, shallow depth of field.

Camera: medium portrait shot, eye-level perspective, natural indoor snapshot, soft direct flash mixed with warm lamp lighting.

The overall feeling should be cozy, intimate, spontaneous, nostalgic, and genuinely heartwarming.

Extremely photorealistic, no CGI, no illustration, no artificial posing.
```

<a id="photography-23"></a>
### 23. 안개 낀 밤거리에서 회색 페르시안 고양이를 안은 주근깨 여성

작성자 [@harboriis](https://x.com/harboriis) · 9:16 · **[▶ APIKO에서 실행](https://apiko.app/ko/seedream-5-5-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-seedream-5.5-prompts&utm_content=photography-23#photography-23)** · [원본 게시물](https://x.com/harboriis/status/2121947709406117898)

<a href="https://apiko.app/ko/seedream-5-5-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-seedream-5.5-prompts&utm_content=photography-23#photography-23"><img src="https://media.apiko.app/prompts/seedream-5-5-prompts/photography-23.webp" width="320" alt="안개 낀 밤거리에서 회색 페르시안 고양이를 안은 주근깨 여성 – Seedream 5.5"></a>

**프롬프트:**

```text
Ultra-realistic cinematic street portrait of a beautiful young woman with short, messy dark brown bob hair, natural freckles across her nose and cheeks, soft facial features, expressive hazel eyes, and a calm, slightly melancholic expression. She is wearing an oversized, chunky knitted beige wool turtleneck sweater with a thick folded collar covering part of her chin.

She is gently holding a fluffy, light gray Persian cat in her arms. The cat has a round face, dense soft fur, small ears, long whiskers, and striking bright amber-orange eyes, looking directly into the camera.

Environment: A cold, foggy city street at night, with a cinematic urban atmosphere. Blurred pedestrians in the background, soft glowing streetlights, and an out-of-focus orange neon sign behind her. Subtle mist creates depth and atmosphere.

Composition: Vertical portrait, medium close-up framing, subject centered, the woman looking directly into the camera while holding the cat close to her chest. The cat is prominently positioned in the lower center of the frame.

Photography: Shot on an 85mm portrait lens, f/1.8 aperture, shallow depth of field, extremely detailed skin texture, realistic freckles, individual hair strands, highly detailed cat fur, natural facial proportions, soft diffused lighting, cinematic film grain, muted earthy color grading, warm amber highlights mixed with cool greenish-gray shadows.

Photorealistic editorial fashion photography, authentic candid street photography, atmospheric cinematic lighting, subtle vintage film aesthetic, professional photography, ultra-detailed, 8K quality.

Aspect ratio: 9:16 portrait.
```

<a id="photography-24"></a>
### 24. 청록색 벽 앞 창가 빛에서 찍은 스마트폰 셀피

작성자 [@low_sub_AI](https://x.com/low_sub_AI) · 9:16 · **[▶ APIKO에서 실행](https://apiko.app/ko/seedream-5-5-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-seedream-5.5-prompts&utm_content=photography-24#photography-24)** · [원본 게시물](https://x.com/low_sub_AI/status/2123528239570428284)

<a href="https://apiko.app/ko/seedream-5-5-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-seedream-5.5-prompts&utm_content=photography-24#photography-24"><img src="https://media.apiko.app/prompts/seedream-5-5-prompts/photography-24.webp" width="320" alt="청록색 벽 앞 창가 빛에서 찍은 스마트폰 셀피 – Seedream 5.5"></a>

**프롬프트:**

```text
かわいい20代前半の成人日本人女性が、自宅の明るい室内でスマートフォンのインカメラを使って何気なく撮影した近距離セルフィー。

カメラと顔の距離は約20cm。スマートフォンを目線の高さに構え、顔と上半身を画面いっぱいに大きく写したアングル。
縦4:5のポートレート写真。顔、肩までが大きく入る。スマホ自撮り特有のわずかな広角感と近距離パース。
顔のアップが主役の構図で、被写体との距離が近く、親密で自然な雰囲気。

輪郭は非常に小さく顎はシャープな丸顔。
中顔面は短く顔面の余白も少ない。
おでこも狭く頭頂部も短い。
ダークブラウンの瞳で可愛らしい大きな目をしているがやさしい印象、目力は強くない。
幅広二重で瞼の外側は幅広い。
たれ目。たぬき顔。瞼の外側は幅広い。
大きな涙袋、細めで整ったブラウンの平行眉。
長いまつ毛。
はなすじのとおったコンパクトで短い鼻。鼻先は特に小さい。
小さめの口元、淡いコーラルピンクのツヤのあるリップ。
ほんのりピンクのチーク。
透明感のある色白の肌。毛穴や肌のきめ、わずかなざらつきが自然に見える、なめらかだが均一すぎないリアルな肌質。過度な美肌補正はしない。

髪は黒髪の胸丈までのロングストレート。
胸あたりまで伸びた髪。
前髪は少し重ためのシースルーバング、顔の両側を髪が自然に包み込む。毛先はほぼストレート。
適度なツヤ感があり、柔らかく自然な髪質。
横髪は軽く頬を覆い、毛先は内側にカールしている。
髪の内側や毛束の重なりには自然な陰影があり、背景からやわらかく分離して見える。

布越しに伝わる強い立体感、華奢な腕、狭い肩幅、メリハリのある体型。
不自然に誇張せず、自然な身体の厚みと立体感が伝わる。

表情はカメラをまっすぐ見ながら、口をほんの少しだけ開いた自然で可愛い表情。
作り込みすぎた笑顔ではなく、少し無防備で落ち着いた雰囲気。
首をわずかに傾けている。
目元はやわらかいが、視線はしっかりこちらを見ている。

画面左側の手を軽く握り、口元に当てる
袖で手首付近まで覆われた状態。
手は顔より少し手前にあり、近距離撮影によってわずかに大きく見える。
指は自然で整っていて、破綻がない。

衣装はブラックのニットトップス。
ハイネックの薄手で柔らかい細めのニット素材。
長い袖が手の甲付近までかかっている。
体のラインに沿って自然な布のシワ、厚み、テンションが見える。
フィット感はあるが不自然にタイトすぎず、やわらかい素材感が伝わる。

背景はターコイズブルーのシンプルな室内。
ざらざらとした質感の塗り壁と画面左下に白いベッドシーツが少しだけ見える。
背景の情報量は極めて少なく、生活感は控えめ。
ただし背景は白飛びしすぎず、人物よりわずかに暗めに保たれ、髪や肩、腕の輪郭が背景から自然に分離して見える。
人物と背景の境界が淡く溶けすぎず、やわらかな明暗差で立体感が出ている。

窓から入る柔らかな昼間の自然光。
光は顔の斜め前方30〜45度ほどの位置からやさしく差し込み、全体としては明るくナチュラルだが、完全にフラットではない。
頬の片側、鼻の脇、目のくぼみ、涙袋の下、顎下、首元、髪の内側、ニットのしわにごく自然で淡い影が入り、顔と上半身の立体感が感じられる。
硬い影やドラマチックすぎる陰影ではなく、あくまでスマホ自撮りらしい自然な陰影。
露出は明るめだが、白く霞みすぎず、コントラストはやや控えめながらも立体感が失われない。
瞳には小さく自然なキャッチライト。
明るく清潔感のある日本のスマホ自撮りらしい色調だが、眠い写りにはしない。

iPhoneのフロントカメラで撮影したような雰囲気。
フォトリアスティック。
柔らかく拡散した自然光。
明るめの露出。
スマートフォンらしい自然なダイナミックレンジだが、暗部を持ち上げすぎず、陰影と立体感を保った写り。
HDR画質、甘いピント。
肌はなめらかだが不自然すぎず、瞳はくっきり。
髪や服はやや柔らかめの描写。
日本のカジュアルな自撮り。
写実的。
リアルな写真表現。
自然な陰影、自然な立体感、背景とのやわらかな分離感。
プロのスタジオ撮影ではなく、一般的な日本のスマホで撮った自然なセルフィー写真。

Negative

濃すぎるメイク、西洋人風の顔立ち、面長の顔、縦長の顔、卵形の輪郭、
不自然に白すぎる肌、プラスチックのような肌、ワックスのような肌、
過剰な美肌補正、肌のディテール消失、肌質の強調しすぎ、毛穴の誇張、
太すぎる眉、厚すぎる唇、強すぎる笑顔、
口を大きく開けた笑顔、歯を見せた笑顔、
ショートヘア、強い巻き髪、金髪、青みの強い黒髪、
乱れた前髪、過度な髪のツヤ、
ドラマチックすぎる照明、硬い影、映画風ライティング、
暗い背景、情報量の多い部屋、高級感の強い室内、
プロのファッション撮影のような雰囲気、
一眼レフ特有の強いボケ、極端に浅い被写界深度、
引きの構図、全身、被写体が遠い、
魚眼のような歪み、極端な広角、
大きすぎる手、指の破綻、指が多い、指が癒着している、
左右非対称すぎる目、寄り目、顔の崩れ、
のっぺりした照明、影のない顔、白く霞んだ描写、コントラスト不足、
背景と人物が溶ける描写、過度なHDR、暗部を持ち上げすぎた写り、
ミルキーすぎる低コントラスト、眠いトーン、淡すぎる写り、
文字、ロゴ、透かし、同じ顔

n=4
```

<a id="photography-25"></a>
### 25. 노을 지는 해변에서 서로를 안아 올리는 커플, 아나모픽 50mm

작성자 [@johnAGI168](https://x.com/johnAGI168) · 9:16 · **[▶ APIKO에서 실행](https://apiko.app/ko/seedream-5-5-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-seedream-5.5-prompts&utm_content=photography-25#photography-25)** · [원본 게시물](https://x.com/johnAGI168/status/2123084566806348175)

<table>
<tr><td align="center"><a href="https://apiko.app/ko/seedream-5-5-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-seedream-5.5-prompts&utm_content=photography-25#photography-25"><img src="https://media.apiko.app/prompts/seedream-5-5-prompts/photography-25.webp" width="260" alt="노을 지는 해변에서 서로를 안아 올리는 커플, 아나모픽 50mm – Seedream 5.5 1"></a></td><td align="center"><a href="https://apiko.app/ko/seedream-5-5-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-seedream-5.5-prompts&utm_content=photography-25#photography-25"><img src="https://media.apiko.app/prompts/seedream-5-5-prompts/photography-25-2.webp" width="260" alt="노을 지는 해변에서 서로를 안아 올리는 커플, 아나모픽 50mm – Seedream 5.5 2"></a></td></tr>
</table>

**프롬프트:**

```text
A cinematic romantic still photograph captured on a 35mm motion picture camera — a slightly low-angle medium three-quarter shot of an extraordinarily attractive, movie-star-caliber young East Asian couple embracing on a tropical beach at golden-hour sunset, capturing the joyful moment as the man effortlessly lifts the woman high into the air against a pastel pink and gold twilight sky.

The strikingly handsome, tall, broad-shouldered man in his mid-20s possesses sculpted aristocratic bone structure, a sharp chiseled jawline, a high straight nose bridge, deep expressive eyes, and effortlessly styled tousled jet-black hair. Wearing an unbuttoned relaxed black linen shirt with rolled sleeves, his strong arms wrap securely around her thighs to lift her upward as he gazes up at her with a warm, captivating smile. The breathtakingly gorgeous, slender woman features an exquisite delicate side profile, graceful swan neck, luminous rosy-flushed porcelain skin, and a sculpted bare back. Wearing a lightweight white backless spaghetti-strap sundress tied with a large silk ribbon bow at her lower back, she rests her hands on his shoulders and looks down into his eyes with an enchanting, shy smile. Captured mid-motion, her lustrous dark chestnut hair and trailing white dress ribbons sweep dramatically through the sea breeze.

The setting is a serene tropical coastline with soft-focus palm tree silhouettes along the shore beneath a dreamy sky blending from twilight blue into warm pink and glowing sunset gold. Strong golden backlighting wraps her flying hair, bare back, and sheer flowing fabric in radiant warm rim light, while floating sun-kissed bokeh particles shimmer in the hazy sea air.

Captured with a wide-latitude cinema package and a 50mm vintage anamorphic lens at f/2.0, producing creamy oval bokeh, soft organic halation, and gentle lens flare. Flattering, fine, even real human skin with warm subsurface scattering, strand-by-strand windblown hair physics, natural linen and chiffon textures, and fine 35mm theatrical film grain — photographed on real film, never CGI, never plastic, never 3D render.
```

<a id="photography-26"></a>
### 26. 어두운 방에서 얼굴을 마주 댄 남녀 클로즈업, 림 라이트

작성자 [@johnAGI168](https://x.com/johnAGI168) · 3:4 · **[▶ APIKO에서 실행](https://apiko.app/ko/seedream-5-5-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-seedream-5.5-prompts&utm_content=photography-26#photography-26)** · [원본 게시물](https://x.com/johnAGI168/status/2120506337821917644)

<a href="https://apiko.app/ko/seedream-5-5-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-seedream-5.5-prompts&utm_content=photography-26#photography-26"><img src="https://media.apiko.app/prompts/seedream-5-5-prompts/photography-26.webp" width="320" alt="어두운 방에서 얼굴을 마주 댄 남녀 클로즈업, 림 라이트 – Seedream 5.5"></a>

**프롬프트:**

```text
A cinematic vertical 3:4 romantic drama still photograph captured at eye level — a tight, emotional face-to-face side-profile close-up of a gorgeous young East Asian woman and an exceptionally handsome young East Asian man facing each other closely in a dimly lit room.

On the left in right-facing profile, the woman possesses elite K-drama lead beauty with sleek dark brown hair tucked behind her ear, delicate features, slightly furrowed brows, and softly parted lips filled with tender concern. Dressed in a light cream-beige long-sleeve cardigan over a pastel floral top with a delicate silver heart necklace, she gently lifts her hand to cup the side of the man's cheek near his ear. On the right in left-facing profile, the strikingly handsome man features soft chestnut middle-parted hair with wispy fringe strands over his brow, a clean jawline, and vulnerable, intense eyes gazing back into hers, wearing a minimalist black crewneck t-shirt.

The setting is a softly out-of-focus dark charcoal interior speckled with faint, luminous dust motes. Soft rim lighting gently illuminates the edges of their hair and facial profiles while casting deep, moody shadows behind them, evoking a bittersweet, heartfelt cinematic tension.

Captured on a 50mm cinema prime at f/1.8 with shallow depth of field, delicate highlight bloom, and fine 35mm film grain in an M1 narrative drama register. Authentic human skin with fine pores, natural biological warmth, and tangible fabric folds — cinematic frame, strictly no CGI, no 3D render, no plastic skin, no artificial smoothing.
```

<a id="photography-27"></a>
### 27. 해변 나무 그늘에서 밀짚모자를 쓰고 쉬는 여행 스냅

작성자 [@kriaszone](https://x.com/kriaszone) · 3:4 · **[▶ APIKO에서 실행](https://apiko.app/ko/seedream-5-5-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-seedream-5.5-prompts&utm_content=photography-27#photography-27)** · [원본 게시물](https://x.com/kriaszone/status/2125571798112915492)

<a href="https://apiko.app/ko/seedream-5-5-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-seedream-5.5-prompts&utm_content=photography-27#photography-27"><img src="https://media.apiko.app/prompts/seedream-5-5-prompts/photography-27.webp" width="320" alt="해변 나무 그늘에서 밀짚모자를 쓰고 쉬는 여행 스냅 – Seedream 5.5"></a>

**프롬프트:**

```text
An authentic, natural-looking travel photograph taken on an island. A woman rests in the shade by the seaside, leaning casually against the trunk of a sturdy tree. One hand lightly touches the brim of her straw hat, which is stirred ever so slightly by the sea breeze; her posture is relaxed and at ease—the kind of moment captured spontaneously during a journey. The shot is framed from the side or back, avoiding a focus on facial features and leaving age, ethnicity, or specific identity ambiguous. The subject and the tree trunk are positioned in the mid-ground, with the canopy and tropical foliage above casting a soft, dappled shade. In the foreground, a clean, light-colored sandy beach with sparse natural vegetation is visible, while the calm sea and a clear horizon stretch out in the distance, creating an open, well-layered environment. The 3:4 vertical composition establishes a natural balance between the subject, the tree, and the island seascape, while maintaining ample surrounding space. Shot from roughly eye level, the medium-to-long-range framing ensures the island setting remains clearly discernible. Soft, natural daylight filters through the leaves, creating a delicate, dappled play of light and shadow; the subject rests in a bright, comfortable patch of shade, with skin tones and environmental exposure rendered naturally—neither overexposed nor overly dramatic. The color palette is fresh and harmonious, dominated by the soft blue-greens of the sea, the warm, light tones of the sand, and the natural green of the foliage, with the straw hat revealing its authentic woven texture. The overall atmosphere is one of relaxation, tranquility, and pleasant vacation vibes. It possesses the quality of a genuine travel snapshot—natural in its details and relaxed in its composition—free from excessive retouching, exaggerated filters, intense saturation, or the staged, artificial feel of a studio photoshoot.
```

<a id="photography-28"></a>
### 28. 빈티지 CCD 느낌의 유럽 구시가지 돌길 저녁 스냅

작성자 [@kriaszone](https://x.com/kriaszone) · 3:4 · **[▶ APIKO에서 실행](https://apiko.app/ko/seedream-5-5-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-seedream-5.5-prompts&utm_content=photography-28#photography-28)** · [원본 게시물](https://x.com/kriaszone/status/2125579631390826617)

<a href="https://apiko.app/ko/seedream-5-5-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-seedream-5.5-prompts&utm_content=photography-28#photography-28"><img src="https://media.apiko.app/prompts/seedream-5-5-prompts/photography-28.webp" width="320" alt="빈티지 CCD 느낌의 유럽 구시가지 돌길 저녁 스냅 – Seedream 5.5"></a>

**프롬프트:**

```text
A vintage-style CCD street photograph, captured in a 3:4 vertical format. A woman walks naturally along a cobblestone street in an old European town; her gait is relaxed and casual, with her body turned slightly toward the camera—as if captured spontaneously by a travel companion. She might also be glancing back while in motion, appearing completely at ease rather than posed. She wears simple, comfortable travel attire—such as a lightweight jacket, a plain top, and well-fitted trousers—complemented by a practical small bag, creating an understated, natural look. The subject is framed in a medium-to-long shot, encompassing her full figure; the composition suggests a candid, "point-and-shoot" aesthetic, with the subject not necessarily centered. The cobblestone path in the foreground draws the eye into the distance, flanked by architectural details typical of old European towns: light-colored stone or stucco facades, arched doorways and windows, wooden frames, wrought-iron balconies, and storefronts. The perspective offers clear depth, without identifying any specific city or landmark. Soft, natural evening light bathes the street and buildings, enhanced by the subtle use of an on-camera CCD flash; this results in natural exposure on the subject’s face and clothing, with soft shadows and a faint, ethereal glow around highlights. The image captures the distinct texture of early digital CCD cameras: a slight dreaminess, soft highlights, a fine, subtle grain, and a warm, gently faded color palette with restrained tonal shifts—all while maintaining clear definition in the subject’s silhouette, clothing, and architectural textures. The overall atmosphere is that of an authentic travel snapshot—vintage yet clean, relaxed, and possessing a subtle cinematic quality. The image should be free from severe out-of-focus blur, excessive haziness, artificial wear (such as dirt, scratches, or damage), exaggerated filters, overly saturated colors, staged posing, or text watermarks.
```

<a id="photography-29"></a>
### 29. 흐린 시골 비포장도로의 낡은 파란 픽업트럭에 기댄 여성 화보

작성자 [@saniaspeaks_](https://x.com/saniaspeaks_) · 3:4 · **[▶ APIKO에서 실행](https://apiko.app/ko/seedream-5-5-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-seedream-5.5-prompts&utm_content=photography-29#photography-29)** · [원본 게시물](https://x.com/saniaspeaks_/status/2122667263375425682)

<a href="https://apiko.app/ko/seedream-5-5-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-seedream-5.5-prompts&utm_content=photography-29#photography-29"><img src="https://media.apiko.app/prompts/seedream-5-5-prompts/photography-29.webp" width="320" alt="흐린 시골 비포장도로의 낡은 파란 픽업트럭에 기댄 여성 화보 – Seedream 5.5"></a>

**프롬프트:**

```text
Create an ultra-realistic 8K editorial fashion photograph of a young European woman standing casually beside an old, weathered vintage pickup truck on a deserted countryside dirt road.

Character appearance: A young European woman with pale natural skin, delicate facial features, subtle freckles, deep brown eyes, and a short messy black bob haircut with soft, uneven bangs. Her expression is calm, slightly serious, effortless and natural.

Outfit: An oversized faded blue denim jacket with worn fabric and realistic stitching, a black vintage graphic band T-shirt underneath, layered black necklaces, a black belt, and loose dark charcoal jeans. Both hands casually tucked into the jacket pockets.

Pose and composition: She is leaning her back and hip against the side of an old rusty light-blue pickup truck, standing with one leg slightly bent. Her body is angled naturally while her face looks directly toward the camera. Capture her from approximately mid-thigh upward, with the truck occupying the left side of the frame.

Environment: A quiet rural countryside setting with an old dirt road extending into the distance, dry grass, scattered trees, and an overcast pale grey sky. The pickup truck has faded blue paint, visible rust patches, dusty windows, and authentic vintage wear.

Photography style: Authentic 35mm analog film photography, early 2000s European indie-film aesthetic, muted earthy colors, soft natural overcast daylight, subtle film grain, realistic skin texture, natural imperfections, soft shadows, documentary-style composition, slightly imperfect candid framing.

Image quality: Extremely photorealistic, 8K ultra-high resolution, finely detailed facial features, individual hair strands, realistic denim texture, authentic rust and weathering, professional photography, sharp subject focus, natural depth of field.

Important: Preserve realistic human anatomy and natural proportions. No beauty filters, no artificial skin smoothing, no exaggerated makeup, no illustration, no CGI, no text overlays, no watermark. Vertical 3:4 portrait composition.
```

<a id="photography-30"></a>
### 30. 역광 속 화려한 보헤미안 재킷과 비즈 귀걸이 야외 화보

작성자 [@saniaspeaks_](https://x.com/saniaspeaks_) · 3:4 · **[▶ APIKO에서 실행](https://apiko.app/ko/seedream-5-5-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-seedream-5.5-prompts&utm_content=photography-30#photography-30)** · [원본 게시물](https://x.com/saniaspeaks_/status/2124486102765515093)

<a href="https://apiko.app/ko/seedream-5-5-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-seedream-5.5-prompts&utm_content=photography-30#photography-30"><img src="https://media.apiko.app/prompts/seedream-5-5-prompts/photography-30.webp" width="320" alt="역광 속 화려한 보헤미안 재킷과 비즈 귀걸이 야외 화보 – Seedream 5.5"></a>

**프롬프트:**

```text
Create an ultra-photorealistic fashion portrait of a naturally beautiful young adult woman wearing an extravagant colorful vintage-inspired outfit.

Character Appearance:
A young East Asian woman with delicate natural facial features, warm fair skin, soft brown almond-shaped eyes, naturally defined eyebrows, subtle freckles, a small beauty mark near the lower cheek, and naturally glossy muted pink lips. Her hair is dark brown, short-to-medium length, messy layered shag haircut with soft wispy bangs, natural volume and numerous loose flyaway strands.

Hair Details:
Beautifully messy, voluminous dark brown hair with individual strands illuminated by sunlight. Natural movement, imperfect texture and loose strands framing both sides of her face.

Outfit:
An oversized, richly patterned vintage bohemian jacket featuring vibrant orange, red, turquoise, emerald green, pink and cream colors. Intricate decorative motifs, embroidered-looking patterns, traditional textile-inspired prints and layered fabrics. Underneath, a colorful patterned top with a beige crossbody bag strap running diagonally across her chest.

Accessories:
Large statement ethnic-inspired dangling earrings featuring colorful beads, miniature decorative ornaments, tassels and intricate details.

Pose and Expression:
Medium close-up portrait from the waist upward. Her body is slightly turned while her face looks directly toward the camera. A calm, naturally expressive gaze with slightly parted lips. Relaxed shoulders and effortless candid posture.

Environment:
An outdoor urban setting with a softly blurred architectural background, natural greenery and subtle circular bokeh highlights. Background should remain unobtrusive and beautifully out of focus.

Lighting:
Bright natural daylight with beautiful backlighting illuminating her messy hair. Soft sunlight highlights across her face, realistic facial shadows, delicate light reflections and natural skin tones.

Photography Style:
Premium editorial fashion photography, authentic 85mm DSLR portrait, shallow depth of field, cinematic natural light, realistic optical bokeh, subtle film grain, lifelike colors, documentary-style candid composition.

Image Quality:
Ultra-photorealistic RAW DSLR photography, 8K ultra-high resolution, incredibly detailed skin pores, natural facial imperfections, individual eyelashes, realistic hair strands, intricate fabric patterns, detailed embroidery and authentic textile textures.

Negative Instructions:
No plastic skin, no excessive beauty filters, no artificial smoothness, no CGI, no illustration, no anime, no distorted hands, no unnatural facial proportions, no text, no typography, no watermark.

Vertical 3:4 portrait composition.
```

<a id="photography-31"></a>
### 31. 안뜰 카메라 위치 및 구도 비교 사진

작성자 [@FlyAIgh](https://x.com/FlyAIgh) · 4:5 · **[▶ APIKO에서 실행](https://apiko.app/ko/seedream-5-5-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-seedream-5.5-prompts&utm_content=photography-31#photography-31)** · [원본 게시물](https://x.com/FlyAIgh/status/2125341188349976836)

단순 구도 키워드만 쓴 경우와 카메라 위치·전경 프레이밍을 구체적으로 지정한 안뜰 장면을 나란히 비교합니다.

<a href="https://apiko.app/ko/seedream-5-5-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-seedream-5.5-prompts&utm_content=photography-31#photography-31"><img src="https://media.apiko.app/prompts/seedream-5-5-prompts/photography-31.webp" width="320" alt="안뜰 카메라 위치 및 구도 비교 사진 – Seedream 5.5"></a>

**프롬프트:**

```text
into an image prompt barely moved the camera. Writing where the camera sits did.

Seedream 5.5 Pro, five scenes, two versions each. Left: the scene plus one composition term. Right: the same scene plus a sentence on where the camera is and what it shoots through.

Courtyard.
```

<a id="photography-32"></a>
### 32. 토성 고리 위 우주복 헬멧 너머의 키스

작성자 [@ImageGardener](https://x.com/ImageGardener) · 16:9 · **[▶ APIKO에서 실행](https://apiko.app/ko/seedream-5-5-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-seedream-5.5-prompts&utm_content=photography-32#photography-32)** · [원본 게시물](https://x.com/ImageGardener/status/2123095034853564595)

토성 상공에 떠 있는 두 우주비행사가 헬멧 너머로 입맞춤을 나누는 장면을 시네마틱 SF 화풍으로 비교합니다.

<a href="https://apiko.app/ko/seedream-5-5-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-seedream-5.5-prompts&utm_content=photography-32#photography-32"><img src="https://media.apiko.app/prompts/seedream-5-5-prompts/photography-32.webp" width="480" alt="토성 고리 위 우주복 헬멧 너머의 키스 – Seedream 5.5"></a>

**프롬프트:**

```text
A kiss through two helmets above Saturn. Same prompt: three Seedream 5.5 outputs (A–C) and one Seedream 5.0 Pro. Prompt developed with ChatGPT Astra.

Full prompt:
```

<a id="photography-33"></a>
### 33. 이미 지나가 버린 내일의 사진

작성자 [@FramezeroAI](https://x.com/FramezeroAI) · 16:9 · **[▶ APIKO에서 실행](https://apiko.app/ko/seedream-5-5-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-seedream-5.5-prompts&utm_content=photography-33#photography-33)** · [원본 게시물](https://x.com/FramezeroAI/status/2124155148243279997)

내일이 찍힌 사진을 발견했지만 그 내일이 이미 일어나 버렸다는 시적 역설을 담은 분위기 있는 콘셉트 사진입니다.

<a href="https://apiko.app/ko/seedream-5-5-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-seedream-5.5-prompts&utm_content=photography-33#photography-33"><img src="https://media.apiko.app/prompts/seedream-5-5-prompts/photography-33.webp" width="480" alt="이미 지나가 버린 내일의 사진 – Seedream 5.5"></a>

**프롬프트:**

```text
He found a photograph of tomorrow.

But tomorrow had already happened.
```

<a id="text-design"></a>
## • 글자, 포스터, 디자인

> 신문, 인포그래픽, 표지, 라벨, 아이콘처럼 글자가 정확해야 하는 작업. · 11개

<a id="text-design-01"></a>
### 34. 문학 특집 신문 셰익스피어 크로니클

작성자 [@ByteDance Seed](https://seed.bytedance.com/en/seedream5_5) · 3:2 · **[▶ APIKO에서 실행](https://apiko.app/ko/seedream-5-5-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-seedream-5.5-prompts&utm_content=text-design-01#text-design-01)** · [원본 게시물](https://seed.bytedance.com/en/seedream5_5)

<a href="https://apiko.app/ko/seedream-5-5-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-seedream-5.5-prompts&utm_content=text-design-01#text-design-01"><img src="https://media.apiko.app/prompts/seedream-5-5-prompts/text-design-01.webp" width="480" alt="문학 특집 신문 셰익스피어 크로니클 – Seedream 5.5"></a>

**프롬프트:**

```text
Design a landscape literary newspaper with the masthead “THE SHAKESPEARE CHRONICLE” and the headline “WILLIAM SHAKESPEARE”. On warm ivory paper, illustrate Shakespeare and the Globe Theatre in black engraving, with muted blue clouds and waves weaving through the page. Arrange seven short articles in English around the illustrations, using bold serif headings and legible small type.
```

<a id="text-design-02"></a>
### 35. 거리 인쇄 주제의 그라피티 콜라주 포스터

작성자 [@ByteDance Seed](https://seed.bytedance.com/en/seedream5_5) · 3:4 · **[▶ APIKO에서 실행](https://apiko.app/ko/seedream-5-5-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-seedream-5.5-prompts&utm_content=text-design-02#text-design-02)** · [원본 게시물](https://seed.bytedance.com/en/seedream5_5)

<a href="https://apiko.app/ko/seedream-5-5-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-seedream-5.5-prompts&utm_content=text-design-02#text-design-02"><img src="https://media.apiko.app/prompts/seedream-5-5-prompts/text-design-02.webp" width="320" alt="거리 인쇄 주제의 그라피티 콜라주 포스터 – Seedream 5.5"></a>

**프롬프트:**

```text
Create a graffiti collage poster about collaborative street printing, using lime green, aubergine purple and mint over a gray-white photocopied paper texture. Oversized “PRINT PLAY!” lettering overlaps diagonally. A grayscale printmaker at the upper right holds a roller and print sample, with printing tools and handwritten phrases including “MAKE A MARK” and “PASS IT ON” below. Preserve matte halftone ink, fine grain and legible lettering in a layered, asymmetric composition.
```

<a id="text-design-03"></a>
### 36. 인포그래픽 포스터 From Seed to Salad

작성자 [@ByteDance Seed](https://seed.bytedance.com/en/seedream5_5) · 3:4 · **[▶ APIKO에서 실행](https://apiko.app/ko/seedream-5-5-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-seedream-5.5-prompts&utm_content=text-design-03#text-design-03)** · [원본 게시물](https://seed.bytedance.com/en/seedream5_5)

<a href="https://apiko.app/ko/seedream-5-5-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-seedream-5.5-prompts&utm_content=text-design-03#text-design-03"><img src="https://media.apiko.app/prompts/seedream-5-5-prompts/text-design-03.webp" width="320" alt="인포그래픽 포스터 From Seed to Salad – Seedream 5.5"></a>

**프롬프트:**

```text
Create an illustrated infographic poster titled “FROM SEED TO SALAD” on warm-white paper with a handmade print texture. One continuous path snakes across three tiers, linking six numbered stages in order: SOW, SPROUT, GROW, TEND, HARVEST and SHARE. Five correctly directed arrows connect the sequence. Pair miniature gardening scenes and English descriptions with each stage, keeping the reading order clear, lettering legible and colors soft yet varied.
```

<a id="text-design-04"></a>
### 37. 중영 이중 언어 모르포나비 인포그래픽

작성자 [@ByteDance Seed](https://seed.bytedance.com/en/seedream5_5) · 16:9 · **[▶ APIKO에서 실행](https://apiko.app/ko/seedream-5-5-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-seedream-5.5-prompts&utm_content=text-design-04#text-design-04)** · [원본 게시물](https://seed.bytedance.com/en/seedream5_5)

<a href="https://apiko.app/ko/seedream-5-5-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-seedream-5.5-prompts&utm_content=text-design-04#text-design-04"><img src="https://media.apiko.app/prompts/seedream-5-5-prompts/text-design-04.webp" width="480" alt="중영 이중 언어 모르포나비 인포그래픽 – Seedream 5.5"></a>

**프롬프트:**

```text
A horizontal natural-history infographic titled “蓝闪蝶：一只蝴蝶的微观宇宙”, with the English heading “BLUE MORPHO・A CLOSER LOOK”. A large blue morpho spreads its wings against a black background, surrounded by eight macro-detail modules: antennae, structural color, wing margin, proboscis, compound eye, ventral wing, wing venation and wing scales. Pair Chinese explanations with English terms and observation notes. Preserve legible small text and fine wing textures, with a footer stating that enlarged details are illustrative and not to scale.
```

<a id="text-design-05"></a>
### 38. 작은 글자가 빼곡한 잡지 표지

작성자 [@Dheepanratnam](https://x.com/Dheepanratnam) · 16:9 · **[▶ APIKO에서 실행](https://apiko.app/ko/seedream-5-5-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-seedream-5.5-prompts&utm_content=text-design-05#text-design-05)** · [원본 게시물](https://x.com/Dheepanratnam/status/2119767938173387065)

<a href="https://apiko.app/ko/seedream-5-5-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-seedream-5.5-prompts&utm_content=text-design-05#text-design-05"><img src="https://media.apiko.app/prompts/seedream-5-5-prompts/text-design-05.webp" width="480" alt="작은 글자가 빼곡한 잡지 표지 – Seedream 5.5"></a>

**프롬프트:**

```text
Premium magazine cover design titled “THE FUTURE OF CREATIVE TOOLS”, with a realistic portrait of a stylish creative director in the lower third. Dense small cover lines around the edges: “Issue 24”, “AI Workflows”, “Design Systems”, “Cinematic Image Making”, “Inside the Studio”, “November 2026”. Clean modern serif masthead, precise kerning, crisp letterforms, editorial grid, muted cream background, subtle paper texture, high-end print-design layout. All text must be spelled exactly as written, no distorted letters, no duplicated words, no gibberish.
```

<a id="text-design-06"></a>
### 39. 작은 글자가 있는 세럼 패키지 목업

작성자 [@Dheepanratnam](https://x.com/Dheepanratnam) · 16:9 · **[▶ APIKO에서 실행](https://apiko.app/ko/seedream-5-5-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-seedream-5.5-prompts&utm_content=text-design-06#text-design-06)** · [원본 게시물](https://x.com/Dheepanratnam/status/2119767938173387065)

<a href="https://apiko.app/ko/seedream-5-5-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-seedream-5.5-prompts&utm_content=text-design-06#text-design-06"><img src="https://media.apiko.app/prompts/seedream-5-5-prompts/text-design-06.webp" width="480" alt="작은 글자가 있는 세럼 패키지 목업 – Seedream 5.5"></a>

**프롬프트:**

```text
Minimalist skincare packaging mock-up on a pale stone pedestal. A frosted-glass serum bottle has a clean label reading exactly “LUMEN — BARRIER REPAIR SERUM”, with smaller text beneath: “30 ml / 1.0 fl oz”. Elegant sans-serif typography, perfectly straight label alignment, crisp small print, realistic glass refraction, soft studio lighting, subtle shadow, premium cosmetic advertising photography, no misspelled words, no extra branding, no watermark.
```

<a id="text-design-07"></a>
### 40. 스위스 스타일 공연 포스터 Night Signal

작성자 [@Dheepanratnam](https://x.com/Dheepanratnam) · 16:9 · **[▶ APIKO에서 실행](https://apiko.app/ko/seedream-5-5-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-seedream-5.5-prompts&utm_content=text-design-07#text-design-07)** · [원본 게시물](https://x.com/Dheepanratnam/status/2119767938173387065)

<a href="https://apiko.app/ko/seedream-5-5-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-seedream-5.5-prompts&utm_content=text-design-07#text-design-07"><img src="https://media.apiko.app/prompts/seedream-5-5-prompts/text-design-07.webp" width="480" alt="스위스 스타일 공연 포스터 Night Signal – Seedream 5.5"></a>

**프롬프트:**

```text
Bold gig poster for an underground electronic music night. Large headline reads exactly “NIGHT SIGNAL”, with supporting text: “Friday 27 November”, “Warehouse 9, London”, “Doors 10PM”. Experimental Swiss-style layout, high-contrast black, off-white and electric blue, grainy risograph texture, sharp geometric typography, intentional negative space, screen-print aesthetic. All words spelled exactly as specified, no extra text, no warped letters, no AI artefacts.
```

<a id="text-design-08"></a>
### 41. 가상의 심해 장어 도감 페이지

작성자 [@ahmetmertugrul](https://x.com/ahmetmertugrul) · 16:9 · **[▶ APIKO에서 실행](https://apiko.app/ko/seedream-5-5-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-seedream-5.5-prompts&utm_content=text-design-08#text-design-08)** · [원본 게시물](https://x.com/ahmetmertugrul/status/2119915956365369596)

<a href="https://apiko.app/ko/seedream-5-5-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-seedream-5.5-prompts&utm_content=text-design-08#text-design-08"><img src="https://media.apiko.app/prompts/seedream-5-5-prompts/text-design-08.webp" width="480" alt="가상의 심해 장어 도감 페이지 – Seedream 5.5"></a>

**프롬프트:**

```text
A vintage naturalist field-guide page, aged cream paper with foxing stains, documenting a fictional deep-sea creature called "Lanternfin Abyssal Eel". Center: a detailed scientific ink-and-watercolor illustration of the eel with bioluminescent spots. Surrounding it, 10 numbered callout labels with thin leader lines, each with a 2-line caption in small serif type (e.g. "3. Photophore cluster — emits pulses at 490 nm to lure prey"). Top header in ornate engraved capitals: "PLATE XLVII — CREATURES OF THE MIDNIGHT ZONE". Bottom: a small data table with columns "Depth", "Length", "Lifespan", "Diet" and three rows of values, plus a tiny scale bar reading "10 cm". Flat top-down scan, every word sharp and legible.
```

<a id="text-design-09"></a>
### 42. 화면 녹화 앱 아이콘 10가지 스타일

작성자 [@vista8](https://x.com/vista8) · 16:9 · **[▶ APIKO에서 실행](https://apiko.app/ko/seedream-5-5-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-seedream-5.5-prompts&utm_content=text-design-09#text-design-09)** · [원본 게시물](https://x.com/vista8/status/2120085580264714732)

<a href="https://apiko.app/ko/seedream-5-5-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-seedream-5.5-prompts&utm_content=text-design-09#text-design-09"><img src="https://media.apiko.app/prompts/seedream-5-5-prompts/text-design-09.webp" width="480" alt="화면 녹화 앱 아이콘 10가지 스타일 – Seedream 5.5"></a>

**프롬프트:**

```text
为一款名叫 Capwise 的录屏软件设计 10 种不同风格的 icon，扁平风格，顶级水平
```

<a id="text-design-10"></a>
### 43. 숏드라마 표지 '13층': 어두운 복도

작성자 [@oran_ge](https://x.com/oran_ge) · 9:16 · **[▶ APIKO에서 실행](https://apiko.app/ko/seedream-5-5-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-seedream-5.5-prompts&utm_content=text-design-10#text-design-10)** · [원본 게시물](https://x.com/oran_ge/status/2120037929615503812)

<a href="https://apiko.app/ko/seedream-5-5-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-seedream-5.5-prompts&utm_content=text-design-10#text-design-10"><img src="https://media.apiko.app/prompts/seedream-5-5-prompts/text-design-10.webp" width="320" alt="숏드라마 표지 '13층': 어두운 복도 – Seedream 5.5"></a>

**프롬프트:**

```text
9:16 竖屏短剧封面。昏暗老楼走廊，尽头一扇半开的电梯门，门上红色 LED 楼层数字「13」是最亮的东西。三行字：顶部标题「第13层」，中部副题「短剧 · 全集上线」，底部一行「别按那个键」。红色数字要跳、字要清楚，三行字居中对称，不许压到人脸。冷绿灰调，走廊纵深要能看出景深，只有电梯里透出一点红光。
```

<a id="text-design-11"></a>
### 44. 부푼 풍선 3D 글자 '夯爆了'

작성자 [@oran_ge](https://x.com/oran_ge) · 3:4 · **[▶ APIKO에서 실행](https://apiko.app/ko/seedream-5-5-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-seedream-5.5-prompts&utm_content=text-design-11#text-design-11)** · [원본 게시물](https://x.com/oran_ge/status/2120037929615503812)

<a href="https://apiko.app/ko/seedream-5-5-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-seedream-5.5-prompts&utm_content=text-design-11#text-design-11"><img src="https://media.apiko.app/prompts/seedream-5-5-prompts/text-design-11.webp" width="320" alt="부푼 풍선 3D 글자 '夯爆了' – Seedream 5.5"></a>

**프롬프트:**

```text
三个膨胀立体大字「夯爆了」，糖果色塑料气球质感，字要撑满画面，字与字之间互相挤压、有前后遮挡，边缘高光通透。浅粉橘色背景，几颗小星星和一团小烟做点缀。字体卡通、笔画圆胖。
```

<a id="transparent-assets"></a>
## • 투명 PNG와 편집

> 네이티브 RGBA 출력: 스티커, 제품 누끼, 반투명 유리, 그리고 한 곳만 바꾸고 나머지는 그대로 두는 편집. · 14개

<a id="transparent-assets-01"></a>
### 45. 달리는 소녀, 프레임마다 투명 레이어

작성자 [@ByteDance Seed](https://seed.bytedance.com/en/seedream5_5) · 2:3 · **[▶ APIKO에서 실행](https://apiko.app/ko/seedream-5-5-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-seedream-5.5-prompts&utm_content=transparent-assets-01#transparent-assets-01)** · [원본 게시물](https://seed.bytedance.com/en/seedream5_5)

<a href="https://apiko.app/ko/seedream-5-5-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-seedream-5.5-prompts&utm_content=transparent-assets-01#transparent-assets-01"><img src="https://media.apiko.app/prompts/seedream-5-5-prompts/transparent-assets-01.webp" width="320" alt="달리는 소녀, 프레임마다 투명 레이어 – Seedream 5.5"></a>

**프롬프트:**

```text
Generate a sequence of images showing a girl running to the right, each on a separate layer with a transparent background.
```

<a id="transparent-assets-02"></a>
### 46. 투명 배경의 만화 스티커 두 세트

작성자 [@ByteDance Seed](https://seed.bytedance.com/en/seedream5_5) · 9:16 · **[▶ APIKO에서 실행](https://apiko.app/ko/seedream-5-5-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-seedream-5.5-prompts&utm_content=transparent-assets-02#transparent-assets-02)** · [원본 게시물](https://seed.bytedance.com/en/seedream5_5)

<a href="https://apiko.app/ko/seedream-5-5-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-seedream-5.5-prompts&utm_content=transparent-assets-02#transparent-assets-02"><img src="https://media.apiko.app/prompts/seedream-5-5-prompts/transparent-assets-02.webp" width="320" alt="투명 배경의 만화 스티커 두 세트 – Seedream 5.5"></a>

**프롬프트:**

```text
Generate two sets of cartoon stickers: one featuring ocean elements and cartoon cats, and the other featuring animals and plants. Keep the background transparent outside the sticker elements in both sets.
```

<a id="transparent-assets-03"></a>
### 47. 파란 털실로 감은 Seedream 5.5 글자

작성자 [@ByteDance Seed](https://seed.bytedance.com/en/seedream5_5) · 16:9 · **[▶ APIKO에서 실행](https://apiko.app/ko/seedream-5-5-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-seedream-5.5-prompts&utm_content=transparent-assets-03#transparent-assets-03)** · [원본 게시물](https://seed.bytedance.com/en/seedream5_5)

<a href="https://apiko.app/ko/seedream-5-5-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-seedream-5.5-prompts&utm_content=transparent-assets-03#transparent-assets-03"><img src="https://media.apiko.app/prompts/seedream-5-5-prompts/transparent-assets-03.webp" width="480" alt="파란 털실로 감은 Seedream 5.5 글자 – Seedream 5.5"></a>

> 📎 이 예시는 참조 이미지를 직접 올려야 합니다.

**프롬프트:**

```text
Create “Seedream 5.5” inspired by the reference texture and style. Use rounded, bold sans-serif letters wrapped in alternating royal-blue and lake-blue yarn, with visible fibers, fuzz and side shadows. Use a 16:9 landscape format with a transparent background outside the lettering.
```

<a id="transparent-assets-04"></a>
### 48. 봉제 캐릭터 넷, 각각 투명 PNG

작성자 [@ByteDance Seed](https://seed.bytedance.com/en/seedream5_5) · 16:9 · **[▶ APIKO에서 실행](https://apiko.app/ko/seedream-5-5-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-seedream-5.5-prompts&utm_content=transparent-assets-04#transparent-assets-04)** · [원본 게시물](https://seed.bytedance.com/en/seedream5_5)

<a href="https://apiko.app/ko/seedream-5-5-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-seedream-5.5-prompts&utm_content=transparent-assets-04#transparent-assets-04"><img src="https://media.apiko.app/prompts/seedream-5-5-prompts/transparent-assets-04.webp" width="480" alt="봉제 캐릭터 넷, 각각 투명 PNG – Seedream 5.5"></a>

**프롬프트:**

```text
Create a playful blue plush 3D cartoon character with a rounded body, big eyes and short limbs. Add three characters in the same style with distinct shapes and expressions. Output each character as a separate image with a transparent background, so the four characters can be separated and combined like puzzle pieces.
```

<a id="transparent-assets-05"></a>
### 49. 편집: 분홍 풍선껌 불기, 나머지 유지

작성자 [@BytePlus ModelArk](https://docs.byteplus.com/en/docs/ModelArk/seedream-5-5) · 3:4 · **[▶ APIKO에서 실행](https://apiko.app/ko/seedream-5-5-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-seedream-5.5-prompts&utm_content=transparent-assets-05#transparent-assets-05)** · [원본 게시물](https://docs.byteplus.com/en/docs/ModelArk/seedream-5-5#multi-turn-editing-consistency)

<table>
<tr><td align="center"><a href="https://apiko.app/ko/seedream-5-5-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-seedream-5.5-prompts&utm_content=transparent-assets-05#transparent-assets-05"><img src="https://media.apiko.app/prompts/seedream-5-5-prompts/transparent-assets-05.webp" width="260" alt="편집: 분홍 풍선껌 불기, 나머지 유지 – Seedream 5.5 1"></a></td><td align="center"><a href="https://apiko.app/ko/seedream-5-5-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-seedream-5.5-prompts&utm_content=transparent-assets-05#transparent-assets-05"><img src="https://media.apiko.app/prompts/seedream-5-5-prompts/transparent-assets-05-2.webp" width="260" alt="편집: 분홍 풍선껌 불기, 나머지 유지 – Seedream 5.5 2"></a></td></tr>
</table>

> 📎 이 예시는 참조 이미지를 직접 올려야 합니다.

**프롬프트:**

```text
Have the person blow a round, semi-transparent pink bubblegum bubble. Preserve the identity, facial features, gaze, hairstyle, pearl earrings, clothing, pose, blue background, composition, and visual style of the person.
```

<a id="transparent-assets-06"></a>
### 50. 음악 플레이어 UI가 있는 크리스마스 아크릴 스탠드

작성자 [@BytePlus ModelArk](https://docs.byteplus.com/en/docs/ModelArk/seedream-5-5) · 2:3 · **[▶ APIKO에서 실행](https://apiko.app/ko/seedream-5-5-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-seedream-5.5-prompts&utm_content=transparent-assets-06#transparent-assets-06)** · [원본 게시물](https://docs.byteplus.com/en/docs/ModelArk/seedream-5-5#transparent-background)

<a href="https://apiko.app/ko/seedream-5-5-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-seedream-5.5-prompts&utm_content=transparent-assets-06#transparent-assets-06"><img src="https://media.apiko.app/prompts/seedream-5-5-prompts/transparent-assets-06.webp" width="320" alt="음악 플레이어 UI가 있는 크리스마스 아크릴 스탠드 – Seedream 5.5"></a>

**프롬프트:**

```text
A transparent acrylic standee with a Christmas theme, a rectangular outline, and a thin white edge on all sides that brings out the transparent material. Use a scrapbook collage style: place a red-and-green two-tone vinyl record with a golden rim at the center, surrounded by a dimensional Christmas wreath of acorn leaves and pine branches. Decorate the wreath with hand-drawn red berries, golden four-pointed stars, reindeer, and snowflake stickers. Overlay a minimalist white music-player UI below, with play/pause controls, a progress bar (01:24 / 04:32), and a volume icon. Use vintage red, forest green, champagne gold, and off-white. Add occasional highlights refracted by the acrylic thickness for a realistic product finish. Set a transparent background.
```

<a id="transparent-assets-07"></a>
### 51. 두 사진에서 스티커를 뽑아 투명 시트로

작성자 [@BytePlus ModelArk](https://docs.byteplus.com/en/docs/ModelArk/seedream-5-5) · 3:2 · **[▶ APIKO에서 실행](https://apiko.app/ko/seedream-5-5-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-seedream-5.5-prompts&utm_content=transparent-assets-07#transparent-assets-07)** · [원본 게시물](https://docs.byteplus.com/en/docs/ModelArk/seedream-5-5#transparent-background)

<table>
<tr><td align="center"><a href="https://apiko.app/ko/seedream-5-5-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-seedream-5.5-prompts&utm_content=transparent-assets-07#transparent-assets-07"><img src="https://media.apiko.app/prompts/seedream-5-5-prompts/transparent-assets-07.webp" width="190" alt="두 사진에서 스티커를 뽑아 투명 시트로 – Seedream 5.5 1"></a></td><td align="center"><a href="https://apiko.app/ko/seedream-5-5-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-seedream-5.5-prompts&utm_content=transparent-assets-07#transparent-assets-07"><img src="https://media.apiko.app/prompts/seedream-5-5-prompts/transparent-assets-07-2.webp" width="190" alt="두 사진에서 스티커를 뽑아 투명 시트로 – Seedream 5.5 2"></a></td><td align="center"><a href="https://apiko.app/ko/seedream-5-5-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-seedream-5.5-prompts&utm_content=transparent-assets-07#transparent-assets-07"><img src="https://media.apiko.app/prompts/seedream-5-5-prompts/transparent-assets-07-3.webp" width="190" alt="두 사진에서 스티커를 뽑아 투명 시트로 – Seedream 5.5 3"></a></td></tr>
</table>

> 📎 이 예시는 참조 이미지를 직접 올려야 합니다.

**프롬프트:**

```text
Extract the sticker elements from Image 1 and Image 2 separately, then place all extracted stickers in one transparent-background image. Preserve each sticker's original text, colors, shapes, and details; remove all background content other than the stickers. Arrange the stickers separately without overlap, with sharp and intact edges.
```

<a id="transparent-assets-08"></a>
### 52. 반투명 유리 해파리 램프

작성자 [@ahmetmertugrul](https://x.com/ahmetmertugrul) · 16:9 · **[▶ APIKO에서 실행](https://apiko.app/ko/seedream-5-5-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-seedream-5.5-prompts&utm_content=transparent-assets-08#transparent-assets-08)** · [원본 게시물](https://x.com/ahmetmertugrul/status/2119920477535719739)

<a href="https://apiko.app/ko/seedream-5-5-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-seedream-5.5-prompts&utm_content=transparent-assets-08#transparent-assets-08"><img src="https://media.apiko.app/prompts/seedream-5-5-prompts/transparent-assets-08.webp" width="480" alt="반투명 유리 해파리 램프 – Seedream 5.5"></a>

**프롬프트:**

```text
Transparent background, PNG with alpha channel. A hand-blown glass jellyfish lamp floating in mid-air: semi-transparent frosted bell with visible internal air bubbles, long trailing tentacles made of thin glass threads that fade from fully opaque at the top to almost invisible at the tips, a faint warm amber glow inside the bell, soft caustic refractions, wisps of translucent steam drifting from the tentacle ends. No background, no ground shadow, clean anti-aliased edges, studio product lighting.
```

<a id="transparent-assets-09"></a>
### 53. 호박색 향수병 투명 소스

작성자 [@Dheepanratnam](https://x.com/Dheepanratnam) · 1:1 · **[▶ APIKO에서 실행](https://apiko.app/ko/seedream-5-5-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-seedream-5.5-prompts&utm_content=transparent-assets-09#transparent-assets-09)** · [원본 게시물](https://x.com/Dheepanratnam/status/2119775195573481859)

<a href="https://apiko.app/ko/seedream-5-5-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-seedream-5.5-prompts&utm_content=transparent-assets-09#transparent-assets-09"><img src="https://media.apiko.app/prompts/seedream-5-5-prompts/transparent-assets-09.webp" width="480" alt="호박색 향수병 투명 소스 – Seedream 5.5"></a>

**프롬프트:**

```text
Studio product asset of a translucent amber glass perfume bottle with a brushed-gold cap, floating centred in the frame. Fully transparent background with native alpha channel, clean accurate edges around the glass, cap and reflections, no background colour bleed, no white halo, no cut-off shadows. Preserve realistic glass refraction and internal liquid. Commercial e-commerce asset, front-facing composition, high detail, suitable for direct placement onto any design background.
```

<a id="transparent-assets-10"></a>
### 54. 전신 스트리트웨어 누끼 소스

작성자 [@Dheepanratnam](https://x.com/Dheepanratnam) · 2:3 · **[▶ APIKO에서 실행](https://apiko.app/ko/seedream-5-5-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-seedream-5.5-prompts&utm_content=transparent-assets-10#transparent-assets-10)** · [원본 게시물](https://x.com/Dheepanratnam/status/2119775195573481859)

<a href="https://apiko.app/ko/seedream-5-5-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-seedream-5.5-prompts&utm_content=transparent-assets-10#transparent-assets-10"><img src="https://media.apiko.app/prompts/seedream-5-5-prompts/transparent-assets-10.webp" width="320" alt="전신 스트리트웨어 누끼 소스 – Seedream 5.5"></a>

**프롬프트:**

```text
Full-body cut-out asset of a stylish young Black male streetwear model wearing an oversized charcoal puffer jacket, baggy denim jeans and white trainers, walking casually. Fully transparent background with native alpha channel, precise edges around curly hair, jacket fibres, shoelaces and fingers, no background remnants, no halo, no clipped limbs. Natural stance, studio-quality lighting from front left, suitable for compositing into a fashion campaign.
```

<a id="transparent-assets-11"></a>
### 55. 반투명 아크릴판을 든 손

작성자 [@Dheepanratnam](https://x.com/Dheepanratnam) · 1:1 · **[▶ APIKO에서 실행](https://apiko.app/ko/seedream-5-5-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-seedream-5.5-prompts&utm_content=transparent-assets-11#transparent-assets-11)** · [원본 게시물](https://x.com/Dheepanratnam/status/2119775195573481859)

<a href="https://apiko.app/ko/seedream-5-5-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-seedream-5.5-prompts&utm_content=transparent-assets-11#transparent-assets-11"><img src="https://media.apiko.app/prompts/seedream-5-5-prompts/transparent-assets-11.webp" width="480" alt="반투명 아크릴판을 든 손 – Seedream 5.5"></a>

**프롬프트:**

```text
PNG asset of a hand holding a clear acrylic sheet with a subtle frosted edge, photographed straight on. The acrylic sheet must have realistic partial transparency, visible refraction and a soft translucent gradient, while the hand and fingers remain fully opaque. Native alpha channel, clean anti-aliased edges, no background, no colour contamination, no harsh cut-out edges. Premium UI/design asset, centred composition.
```

<a id="transparent-assets-12"></a>
### 56. 오버레이용 크롬 리본 로고

작성자 [@Dheepanratnam](https://x.com/Dheepanratnam) · 1:1 · **[▶ APIKO에서 실행](https://apiko.app/ko/seedream-5-5-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-seedream-5.5-prompts&utm_content=transparent-assets-12#transparent-assets-12)** · [원본 게시물](https://x.com/Dheepanratnam/status/2119775195573481859)

<a href="https://apiko.app/ko/seedream-5-5-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-seedream-5.5-prompts&utm_content=transparent-assets-12#transparent-assets-12"><img src="https://media.apiko.app/prompts/seedream-5-5-prompts/transparent-assets-12.webp" width="480" alt="오버레이용 크롬 리본 로고 – Seedream 5.5"></a>

**프롬프트:**

```text
Transparent PNG asset of a floating 3D chrome ribbon logo shape, elegantly twisted like liquid metal, with realistic specular highlights and soft internal reflections. Fully transparent background, native alpha channel, crisp edges around every curve, no background glow, no rectangular bounding artefacts, no drop shadow baked in. Minimal premium brand asset, centred, suitable for overlaying on video or web design.
```

<a id="transparent-assets-13"></a>
### 57. 그림자 없는 깔끔한 투명 PNG 누끼 에셋

작성자 [@KakiponzuX](https://x.com/KakiponzuX) · 5:4 · **[▶ APIKO에서 실행](https://apiko.app/ko/seedream-5-5-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-seedream-5.5-prompts&utm_content=transparent-assets-13#transparent-assets-13)** · [원본 게시물](https://x.com/KakiponzuX/status/2119979776651710778)

배경과 바닥 그림자 없이 깔끔한 알파 채널을 갖춘 완전 투명 배경의 단독 피사체를 생성합니다.

<a href="https://apiko.app/ko/seedream-5-5-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-seedream-5.5-prompts&utm_content=transparent-assets-13#transparent-assets-13"><img src="https://media.apiko.app/prompts/seedream-5-5-prompts/transparent-assets-13.webp" width="480" alt="그림자 없는 깔끔한 투명 PNG 누끼 에셋 – Seedream 5.5"></a>

**프롬프트:**

```text
isolated on a fully transparent background, no background, no ground shadow, transparent PNG with alpha channel
```

<a id="transparent-assets-14"></a>
### 58. 보석 나비 빛 입자 애니메이션 보정

작성자 [@haruuraeadss](https://x.com/haruuraeadss) · 9:16 · **[▶ APIKO에서 실행](https://apiko.app/ko/seedream-5-5-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-seedream-5.5-prompts&utm_content=transparent-assets-14#transparent-assets-14)** · [원본 게시물](https://x.com/haruuraeadss/status/2075035201391255593)

원본 소녀의 옆모습과 등나무 배경을 유지한 채 나비를 투명한 보석빛으로 바꾸고 눈동자에 은은한 빛 궤적을 더합니다.

<a href="https://apiko.app/ko/seedream-5-5-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-seedream-5.5-prompts&utm_content=transparent-assets-14#transparent-assets-14"><img src="https://media.apiko.app/prompts/seedream-5-5-prompts/transparent-assets-14.webp" width="320" alt="보석 나비 빛 입자 애니메이션 보정 – Seedream 5.5"></a>

**프롬프트:**

```text
① 左上の蝶

元画像より、蝶が少しだけ変化しています。

羽の発光が強くなった
紫〜ラベンダーの透明感が増えた
輪郭が少しはっきりした
宝石っぽい光が追加された

② 少女の頬まわり

少女の頬に、小さな光の粒が追加されています。

頬の前にキラキラした点光
蝶から流れてきたような光の軌跡
肌のハイライトが少し増加

③ 全体の光の入り方

画像全体が少し明るく、柔らかくなっています。

左上からの光がやや強い
全体が少し白っぽい
コントラストが少し弱くなった
ふんわり感が増えた

プロンプト

元画像の構図、人物の横顔、顔の輪郭、髪型、花飾り、白いドレス、藤の花の背景、全体の淡いピンクとラベンダーの幻想的な雰囲気はそのまま維持してください。

局所的に、少女の視線の先にいる紫の蝶を、より美しく印象的な「光をまとった宝石のような蝶」に変更してください。蝶の羽は透明感のある紫、水晶、ラベンダー、淡いピンクのグラデーションで、細かな発光粒子と繊細な羽脈を持たせてください。

蝶から少女の瞳へ向かって、細い光の粒子と柔らかな魔法の軌跡を追加してください。光は強すぎず、白飛びさせず、既存の明るく儚い花園の空気感に自然に溶け込ませてください。

少女の紫色の瞳には、蝶の光が小さく反射しているような宝石風のハイライトを少しだけ追加してください。瞳の形、顔立ち、表情、年齢感は変えないでください。

前髪の一部にも、蝶の淡い紫光がわずかに反射しているようにしてください。ただし髪色全体は変えず、ピンクブロンドの柔らかさを維持してください。

全体は高品質な日本アニメイラスト、幻想的、透明感、春の花園、上品、繊細、儚い美しさ。過度な発光、派手な魔法陣、強いコントラスト、顔の変形、衣装変更、背景変更は避けてください。

顔を変えない、横顔を変えない、鼻を変えない、口を変えない、顎を変えない、髪型を変えない、花飾りを変えない、服を変えない、背景全体を変えない、暗くしない、ホラーにしない、強すぎる発光にしない、魔法陣を追加しない、羽を大きくしすぎない、蝶を主役にしすぎない、白飛びさせない、彩度を上げすぎない
```

<a id="illustration-characters"></a>
## • 일러스트와 캐릭터

> 그림책, 캐릭터 시트, 스토리보드, 3×3 밈 시트, 피규어 디자인. · 17개

<a id="illustration-characters-01"></a>
### 59. 과슈 그림책: 구름바다 글라이더 공방

작성자 [@ByteDance Seed](https://seed.bytedance.com/en/seedream5_5) · 3:4 · **[▶ APIKO에서 실행](https://apiko.app/ko/seedream-5-5-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-seedream-5.5-prompts&utm_content=illustration-characters-01#illustration-characters-01)** · [원본 게시물](https://seed.bytedance.com/en/seedream5_5)

<a href="https://apiko.app/ko/seedream-5-5-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-seedream-5.5-prompts&utm_content=illustration-characters-01#illustration-characters-01"><img src="https://media.apiko.app/prompts/seedream-5-5-prompts/illustration-characters-01.webp" width="320" alt="과슈 그림책: 구름바다 글라이더 공방 – Seedream 5.5"></a>

**프롬프트:**

```text
A fantasy picture-book illustration with delicate gouache textures, set in a cloud-sea glider workshop. A bear mechanic steadies the mast, a red panda pilot pulls the sail rope from inside the boat, and an otter assistant approaches in the foreground carrying a wooden securing pin. A low, upward-looking view and gently tilted perspective emphasize the bow, triangular sail and tall timber roof. Cream, deep teal and honey-colored wood create a bright, warm scene of teamwork.
```

<a id="illustration-characters-02"></a>
### 60. 블루베리 캐릭터 보드 BERRY CLUB

작성자 [@ByteDance Seed](https://seed.bytedance.com/en/seedream5_5) · 3:4 · **[▶ APIKO에서 실행](https://apiko.app/ko/seedream-5-5-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-seedream-5.5-prompts&utm_content=illustration-characters-02#illustration-characters-02)** · [원본 게시물](https://seed.bytedance.com/en/seedream5_5)

<a href="https://apiko.app/ko/seedream-5-5-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-seedream-5.5-prompts&utm_content=illustration-characters-02#illustration-characters-02"><img src="https://media.apiko.app/prompts/seedream-5-5-prompts/illustration-characters-02.webp" width="320" alt="블루베리 캐릭터 보드 BERRY CLUB – Seedream 5.5"></a>

**프롬프트:**

```text
Design a vertical blueberry collectible-character board with sky-blue and cream cloud-shaped sections. Use the title “BERRY CLUB” and the Chinese tagline “小小一颗，慢慢快乐”. Feature the main character “莓小蓝” alongside four themed variants: MAIL RUNNER, RAINY DAY, STAR GUARDIAN and BLUEBERRY CHEF. Below, arrange front, side and back views, five expressions and six accessories. Keep consistent character proportions, matte vinyl textures and rounded bilingual typography in a rich, orderly layout.
```

<a id="illustration-characters-03"></a>
### 61. 무지개 우산을 든 페이퍼 퀼링 무용수

작성자 [@yourPlugAI](https://x.com/yourPlugAI) · 2:3 · **[▶ APIKO에서 실행](https://apiko.app/ko/seedream-5-5-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-seedream-5.5-prompts&utm_content=illustration-characters-03#illustration-characters-03)** · [원본 게시물](https://x.com/yourPlugAI/status/2120176960999403776)

<a href="https://apiko.app/ko/seedream-5-5-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-seedream-5.5-prompts&utm_content=illustration-characters-03#illustration-characters-03"><img src="https://media.apiko.app/prompts/seedream-5-5-prompts/illustration-characters-03.webp" width="320" alt="무지개 우산을 든 페이퍼 퀼링 무용수 – Seedream 5.5"></a>

**프롬프트:**

```text
3D paper quilling art of a graceful woman dancing in side-profile. She wears an elegant sleeveless v-neck dress made of intricately coiled paper strips in a vivid rainbow gradient—transitioning seamlessly through yellow, orange, red, magenta, deep purple, royal blue, and emerald green. 

Her long brown hair flows in the wind behind her as she gracefully holds an open quilled umbrella featuring matching rainbow paper panels overhead. She wears bright red high heels, standing atop quilled paper water ripples reflecting vibrant hues. Surrounding her in mid-air are multiple detailed quilled paper butterflies in shades of bright orange, yellow, pink, and sky blue. 

The background is a solid matte dark charcoal grey cardstock, featuring subtle overhead studio directional lighting that casts soft 3D drop shadows underneath the layered paper elements, emphasizing realistic texture and depth. High detail, paper craft sculpture aesthetic, 4k resolution. --ar 2:3
```

<a id="illustration-characters-04"></a>
### 62. 한푸 차림 여의사 턴어라운드 시트

작성자 [@oran_ge](https://x.com/oran_ge) · 16:9 · **[▶ APIKO에서 실행](https://apiko.app/ko/seedream-5-5-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-seedream-5.5-prompts&utm_content=illustration-characters-04#illustration-characters-04)** · [원본 게시물](https://x.com/oran_ge/status/2120037929615503812)

<a href="https://apiko.app/ko/seedream-5-5-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-seedream-5.5-prompts&utm_content=illustration-characters-04#illustration-characters-04"><img src="https://media.apiko.app/prompts/seedream-5-5-prompts/illustration-characters-04.webp" width="480" alt="한푸 차림 여의사 턴어라운드 시트 – Seedream 5.5"></a>

**프롬프트:**

```text
角色设定稿，浅灰白底，竖版。正面、四分之三侧、背面三个全身视图并排，身高比例一致，脚底在同一条线上。人物：二十二岁女医，浅青色交领短半臂加素色长裙，发髻插一支木簪。三视图下方排三个表情头：平静、微忧、含泪。最底部一行标注「沈昭 · 医女 · 二十二岁」。线稿干净、淡彩上色，旁边加一点植物线描做边饰。
```

<a id="illustration-characters-05"></a>
### 63. 컬러 팔레트가 있는 애니 캐릭터 카드

작성자 [@oran_ge](https://x.com/oran_ge) · 16:9 · **[▶ APIKO에서 실행](https://apiko.app/ko/seedream-5-5-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-seedream-5.5-prompts&utm_content=illustration-characters-05#illustration-characters-05)** · [원본 게시물](https://x.com/oran_ge/status/2120037929615503812)

<a href="https://apiko.app/ko/seedream-5-5-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-seedream-5.5-prompts&utm_content=illustration-characters-05#illustration-characters-05"><img src="https://media.apiko.app/prompts/seedream-5-5-prompts/illustration-characters-05.webp" width="480" alt="컬러 팔레트가 있는 애니 캐릭터 카드 – Seedream 5.5"></a>

**프롬프트:**

```text
漫剧人设卡，浅灰底，竖版。同一位角色三个视图：正面、四分之三侧、背面，白发、眼下有一颗小痣、深蓝连帽外套、校服裤。右侧竖排色卡，写上「主色 · 辅色」并给出三个色块。底部标注「林夜 · 十七岁 · 高中生」。二次元赛璐璐上色，边缘线干净，不要多余装饰。
```

<a id="illustration-characters-06"></a>
### 64. 샷 크기를 적은 6컷 스토리보드

작성자 [@oran_ge](https://x.com/oran_ge) · 16:9 · **[▶ APIKO에서 실행](https://apiko.app/ko/seedream-5-5-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-seedream-5.5-prompts&utm_content=illustration-characters-06#illustration-characters-06)** · [원본 게시물](https://x.com/oran_ge/status/2120037929615503812)

<a href="https://apiko.app/ko/seedream-5-5-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-seedream-5.5-prompts&utm_content=illustration-characters-06#illustration-characters-06"><img src="https://media.apiko.app/prompts/seedream-5-5-prompts/illustration-characters-06.webp" width="480" alt="샷 크기를 적은 6컷 스토리보드 – Seedream 5.5"></a>

**프롬프트:**

```text
六格分镜故事板，2 行 3 列，同一角色同一服装同一场景。每格左上角标镜号 1–6，格下一行标注景别：1 全景、2 中景、3 近景、4 特写、5 大特写、6 仰拍（低角度从下往上拍人物）。铅笔线稿风格，淡彩上色，纸面有轻微纸纹，格与格之间用细线分隔。标注文字必须是中文，不要错字。
```

<a id="illustration-characters-07"></a>
### 65. 같은 시각 마을 안팎 2컷

작성자 [@oran_ge](https://x.com/oran_ge) · 16:9 · **[▶ APIKO에서 실행](https://apiko.app/ko/seedream-5-5-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-seedream-5.5-prompts&utm_content=illustration-characters-07#illustration-characters-07)** · [원본 게시물](https://x.com/oran_ge/status/2120037929615503812)

<a href="https://apiko.app/ko/seedream-5-5-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-seedream-5.5-prompts&utm_content=illustration-characters-07#illustration-characters-07"><img src="https://media.apiko.app/prompts/seedream-5-5-prompts/illustration-characters-07.webp" width="480" alt="같은 시각 마을 안팎 2컷 – Seedream 5.5"></a>

**프롬프트:**

```text
左右两格拼成一张，同一天的同一时刻。左格：黄昏村落广角，土墙、晒谷架、远处山脊和炊烟；右格：从屋内门框向外看同一个院子，前景有一盏将熄的油灯和一把缺口柴刀。两格的光线方向、色温、时间必须一致。各带一行中文标注，左格「清河村 · 黄昏」，右格「清河村 · 屋内」。
```

<a id="illustration-characters-08"></a>
### 66. 고래꼬리 소녀 3×3 밈 시트

작성자 [@oran_ge](https://x.com/oran_ge) · 1:1 · **[▶ APIKO에서 실행](https://apiko.app/ko/seedream-5-5-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-seedream-5.5-prompts&utm_content=illustration-characters-08#illustration-characters-08)** · [원본 게시물](https://x.com/oran_ge/status/2120037929615503812)

<a href="https://apiko.app/ko/seedream-5-5-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-seedream-5.5-prompts&utm_content=illustration-characters-08#illustration-characters-08"><img src="https://media.apiko.app/prompts/seedream-5-5-prompts/illustration-characters-08.webp" width="480" alt="고래꼬리 소녀 3×3 밈 시트 – Seedream 5.5"></a>

**프롬프트:**

```text
3×3 九宫格表情包，同一位少女：蓝发、鲸鱼尾巴、白色卫衣。九个格各一句中文标签，写在格中央偏下：只看一集、电子榨菜、再来一集、两倍速、砍头式剧透、真香、上头、断更了、完结撒花。每格配一件小道具（手机、泡面、遥控器、纸巾、行李箱……），九格同一画风、同一角色、同一光线。标签用黑色描边白字，必须九个字都对。格与格之间留细白缝。
```

<a id="illustration-characters-09"></a>
### 67. 펠트 질감 고래꼬리 소녀 피규어

작성자 [@oran_ge](https://x.com/oran_ge) · 1:1 · **[▶ APIKO에서 실행](https://apiko.app/ko/seedream-5-5-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-seedream-5.5-prompts&utm_content=illustration-characters-09#illustration-characters-09)** · [원본 게시물](https://x.com/oran_ge/status/2120037929615503812)

<a href="https://apiko.app/ko/seedream-5-5-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-seedream-5.5-prompts&utm_content=illustration-characters-09#illustration-characters-09"><img src="https://media.apiko.app/prompts/seedream-5-5-prompts/illustration-characters-09.webp" width="480" alt="펠트 질감 고래꼬리 소녀 피규어 – Seedream 5.5"></a>

**프롬프트:**

```text
一只毛绒潮玩，鲸鱼尾少女。奶白色长绒，蓝色围裙，圆头大眼，尾巴自然卷曲。要毛毡质感：绒毛纤维一根根可见，围裙上有针脚，填充物把形体撑得圆但不僵硬。米色无缝背景，柔和棚拍光，正面站立，2:3 竖版，不要文字不要水印。
```

<a id="illustration-characters-10"></a>
### 68. 석조 왕좌에 기댄 중년 기사 3D 캐릭터 시트

작성자 [@ojigombadavid](https://x.com/ojigombadavid) · 3:4 · **[▶ APIKO에서 실행](https://apiko.app/ko/seedream-5-5-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-seedream-5.5-prompts&utm_content=illustration-characters-10#illustration-characters-10)** · [원본 게시물](https://x.com/ojigombadavid/status/2124813493144821979)

<a href="https://apiko.app/ko/seedream-5-5-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-seedream-5.5-prompts&utm_content=illustration-characters-10#illustration-characters-10"><img src="https://media.apiko.app/prompts/seedream-5-5-prompts/illustration-characters-10.webp" width="320" alt="석조 왕좌에 기댄 중년 기사 3D 캐릭터 시트 – Seedream 5.5"></a>

> 📎 이 예시는 참조 이미지를 직접 올려야 합니다.

**프롬프트:**

```text
Full-body character design sheet of one mature, distinguished knight in his early 40s, lounging on a tall stone throne in a relaxed, regal, confident pose, front view with a slight low angle, head to toe and the whole throne fully in frame.

POSE (copy this exactly, as in the reference sketch): the knight sits on the throne seat with his back against the throne, legs crossed with the right knee over the left, the top foot pointing out to the right and the lower leg hanging straight down with the boot flat on the floor. His left arm (on the viewer's left) is raised and bent at the elbow, holding a shiny bronze wine goblet by its stem between his fingers, tilted slightly in a casual toast gesture, with a glint of red wine at the rim. His right arm (on the viewer's right) rests on the throne's armrest, with the forearm raised so his fist leans against his temple and head, giving a bored, cool, thoughtful look. The helmet is off and rests on the throne arm beside him, with the face visible: a calm, smug, half-lidded expression with a faint knowing smirk. The throne has a tall rectangular back with a slightly arched top, two thick armrests with round ends, and a cushioned seat on a low stone base.

Goblet: a heavy medieval-style metal chalice in polished bronze, with a wide bowl, a slim stem, a round knob in the middle of the stem, a flared base, and fine engraved bands around the rim and foot. It has strong glossy highlights and a warm bronze glare, the same polished rose-bronze metal as his armor. Deep red wine shows just below the rim.

Face and age: a man in his early 40s, with a strong jaw, light stubble or a neatly trimmed short beard with a few grey strands, faint smile lines and crow's feet, a slightly furrowed brow, short swept-back hair with silver at the temples. Mature, experienced and confident, not a youthful boy. The face is stylized and smooth in the feature-film animation look, with soft subsurface skin.

Style: smooth stylized 3D feature-film animation, clean sculpted forms with soft rounded edges, SHINY POLISHED ROSE-BRONZE METAL ARMOR with strong glossy specular highlights, bright glare streaks and soft bloom on the pauldrons, breastplate, knee plates and helmet, with gentle reflections and a warm rosy glow along the edges. Detailed woven fabric texture on the cloth parts, soft fabric folds. Faint loose sketch-like contour strokes just outside the silhouette. Exaggerated proportions: oversized shoulder plates, very long legs, slightly small head, big gauntlet hands and boots. No hard facets, no photorealism.

Design: ornate but clean polished rose-bronze plate armor with fine engraved edge trim and rivets, battle-worn with tiny scratches and a few small dents to show a veteran, chainmail at the joints, a short flowing crimson cape draped over one arm of the throne, a leather belt with a cream-wrapped sword grip at his hip and the sword sheathed. The helmet has a crimson plume. The throne is matte pale stone with soft carved details and a deep plum cushion.

Palette (exactly four colors): deep plum-charcoal, polished rose-bronze, pearl cream, crimson red (used sparingly on the cape, plume, wine and cloth).

Lighting: soft studio key light from above with a strong bright rim glare on the metal, gentle grey contact shadow under the throne cast slightly to the right.
Background: pure clean white, no scenery apart from the throne.

Sheet graphics: in the top-left corner, four vertical rounded pill-shaped color bars showing the palette in order: deep plum-charcoal, polished rose-bronze, pearl cream, crimson red. In the top-right corner, a faint light-grey capital letter "A". No other text.
```

<a id="illustration-characters-11"></a>
### 69. 사탕 세계 속 무지개빛 외계인과 젤리 생물들

작성자 [@JasonHeatony7](https://x.com/JasonHeatony7) · 9:16 · **[▶ APIKO에서 실행](https://apiko.app/ko/seedream-5-5-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-seedream-5.5-prompts&utm_content=illustration-characters-11#illustration-characters-11)** · [원본 게시물](https://x.com/JasonHeatony7/status/2123508270409150550)

<a href="https://apiko.app/ko/seedream-5-5-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-seedream-5.5-prompts&utm_content=illustration-characters-11#illustration-characters-11"><img src="https://media.apiko.app/prompts/seedream-5-5-prompts/illustration-characters-11.webp" width="320" alt="사탕 세계 속 무지개빛 외계인과 젤리 생물들 – Seedream 5.5"></a>

**프롬프트:**

```text
A vibrant, high-detail digital illustration featuring a cute, rainbow-colored alien as the central subject. The alien has large, expressive eyes, a joyful expression, and iridescent, scale-like skin. It is positioned in the center of a whimsical candy-themed landscape. The ground is covered in a dense carpet of colorful jellybeans, gumdrops, and various sweets. Surrounding the alien are several small, adorable, round creatures in bright colors like teal, orange, and bright yellow, resembling gummy candies. The background is filled with oversized lollipops and a soft, dreamy, candy-colored sky, creating a magical, high-saturation fantasy atmosphere.
```

<a id="illustration-characters-12"></a>
### 70. 스톱모션 스타일의 보름달 뜬 가을 숲과 가면올빼미

작성자 [@heathergreen](https://x.com/heathergreen) · 3:2 · **[▶ APIKO에서 실행](https://apiko.app/ko/seedream-5-5-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-seedream-5.5-prompts&utm_content=illustration-characters-12#illustration-characters-12)** · [원본 게시물](https://x.com/heathergreen/status/2124488074713260248)

<a href="https://apiko.app/ko/seedream-5-5-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-seedream-5.5-prompts&utm_content=illustration-characters-12#illustration-characters-12"><img src="https://media.apiko.app/prompts/seedream-5-5-prompts/illustration-characters-12.webp" width="480" alt="스톱모션 스타일의 보름달 뜬 가을 숲과 가면올빼미 – Seedream 5.5"></a>

**프롬프트:**

```text
A detailed, high-fantasy digital stop-motion style illustration featuring a majestic barn owl with bright amber eyes perched on a mossy, gnarled tree branch in the foreground. The owl is the central focus, surrounded by a dark, atmospheric forest setting during autumn. The forest floor is dotted with glowing, bioluminescent mushrooms and scattered orange maple leaves. In the background, a mysterious, gothic-style castle looms under a large, luminous full moon in a misty, dark blue sky. To the left, a weathered tombstone with a skull carving stands near a wrought-iron fence and a glowing lantern, enhancing the eerie, magical, and autumnal mood of the scene. The lighting is moody and cinematic, with soft glows emanating from the mushrooms and the distant castle windows.
```

<a id="illustration-characters-13"></a>
### 71. 줄무늬 목도리를 두르고 빛나는 버섯 동굴을 지나는 카피바라

작성자 [@heathergreen](https://x.com/heathergreen) · 3:2 · **[▶ APIKO에서 실행](https://apiko.app/ko/seedream-5-5-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-seedream-5.5-prompts&utm_content=illustration-characters-13#illustration-characters-13)** · [원본 게시물](https://x.com/heathergreen/status/2125575233457226095)

<a href="https://apiko.app/ko/seedream-5-5-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-seedream-5.5-prompts&utm_content=illustration-characters-13#illustration-characters-13"><img src="https://media.apiko.app/prompts/seedream-5-5-prompts/illustration-characters-13.webp" width="480" alt="줄무늬 목도리를 두르고 빛나는 버섯 동굴을 지나는 카피바라 – Seedream 5.5"></a>

**프롬프트:**

```text
A whimsical, high-detail fantasy illustration featuring a cute, anthropomorphic capybara-like creature, wearing a pink and orange striped scarf. The creature is sitting in a small, rustic wooden boat, paddling through a glowing subterranean cavern. It holds a wooden staff with a warm, golden, heart-shaped lantern hanging from the tip, casting a soft light on its face. The surrounding environment is a magical cave filled with bioluminescent pink mushrooms, sparkling water, and distant waterfalls. The lighting contrast is striking, with the warm golden glow of the lantern illuminating the creature against the cool, ethereal pink tones of the cave's magical atmosphere. The water surface shows ripples and reflections of the glowing elements.
```

<a id="illustration-characters-14"></a>
### 72. 유리구슬 꽃과 올빼미 가족이 있는 믹스미디어 밤숲

작성자 [@heathergreen](https://x.com/heathergreen) · 16:9 · **[▶ APIKO에서 실행](https://apiko.app/ko/seedream-5-5-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-seedream-5.5-prompts&utm_content=illustration-characters-14#illustration-characters-14)** · [원본 게시물](https://x.com/heathergreen/status/2123868989411778801)

<a href="https://apiko.app/ko/seedream-5-5-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-seedream-5.5-prompts&utm_content=illustration-characters-14#illustration-characters-14"><img src="https://media.apiko.app/prompts/seedream-5-5-prompts/illustration-characters-14.webp" width="480" alt="유리구슬 꽃과 올빼미 가족이 있는 믹스미디어 밤숲 – Seedream 5.5"></a>

**프롬프트:**

```text
A whimsical, mixed-media style illustration featuring a dark, magical forest scene at night. The composition is dense and layered, centered around a large, detailed owl perched on a gnarled tree branch, with a smaller owlet nestled nearby. The forest is filled with vibrant, stylized flowers that incorporate vintage glass beads as centers. The scene is populated by several millipedes crawling over mushrooms and foliage. The background is a deep, moody blue night sky adorned with multiple stars. The overall aesthetic is textured and folk-art inspired, with a rich color palette of deep greens, earthy browns, and pops of bright red, yellow, and orange, creating a surreal, storybook atmosphere.
```

<a id="illustration-characters-15"></a>
### 73. 어둠 속 괴물 떼와 맞선 참고 캐릭터의 시네마틱 와이드 컷

작성자 [@edizkan_](https://x.com/edizkan_) · 16:9 · **[▶ APIKO에서 실행](https://apiko.app/ko/seedream-5-5-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-seedream-5.5-prompts&utm_content=illustration-characters-15#illustration-characters-15)** · [원본 게시물](https://x.com/edizkan_/status/2123836801706246391)

<a href="https://apiko.app/ko/seedream-5-5-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-seedream-5.5-prompts&utm_content=illustration-characters-15#illustration-characters-15"><img src="https://media.apiko.app/prompts/seedream-5-5-prompts/illustration-characters-15.webp" width="480" alt="어둠 속 괴물 떼와 맞선 참고 캐릭터의 시네마틱 와이드 컷 – Seedream 5.5"></a>

> 📎 이 예시는 참조 이미지를 직접 올려야 합니다.

**프롬프트:**

```text
A loose head-to-toe wide shot of the character from the reference image, braced in a ready stance with an axe drawn, axe is in the design language of the character, with a calm, steady bearing, looking straight into the camera. The whole subject is visible head to toe with generous space around it.

Preserve the uploaded character's exact likeness: same proportions, eye shape, spacing, stylization, silhouette, colors, clothing, and material identity. Do not humanize. Do not alter anatomy or facial structure. No mouth or nose if the uploaded character doesn't have them.

A horror scene; the mood is ominous, tense and mysterious. A tiny warrior holds its ground as a seething tide of monsters closes in from every side. Set in an endless black void with no visible floor or horizon, in no identifiable era, in the dead of night. Thick volumetric fog catching the light as solid glowing volumes, dust motes floating and glinting inside the light, glowing pollen and spores drifting slowly, each a soft point of light. In the foreground, the edge of a clawed, pale-eyed creature emerging from shadow. In the midground, packed ranks of horned, tentacled and winged creatures with glowing eyes, half-hidden in darkness. Far behind, a vast many-eyed shape of countless creatures filling the black. The subject tiny against the scale of the surroundings.

Shot from a low angle, viewpoint at ground level, on a 24mm wide-angle lens, f/2.8, two focus planes, one near and one far, the space between soft. Natural vignette, corners darkening about one stop toward the edges; veiling flare and halation, a bright source washing milky haze across the frame. With the look of clean digital cinema capture. Lit by pulsing energy glow radiating from an object beside the subject from behind at about 135°, hard light, chiaroscuro, no fill, the shadow side falls to pure black, a thin bright white rim outlining the subject from behind, cool 6500K main light with small warm 2800K accents in the scene. The far background glows in one saturated colour behind dark foreground shapes. The surroundings are desaturated grey-brown except one fully saturated accent colour. High-contrast grade with crushed blacks and bright clipped highlights. Composition: layered depth; the subject as a small figure, dwarfed for scale by its surroundings; central focus, visual weight and the brightest contrast at the centre. Rendered as a photoreal live-action film still. Towering dark architecture, candlelight and moonlight, heavy shadow, mist and cold stone. Fine film grain evenly across the image, red-orange halation glowing around the brightest highlights.

Aspect ratio 16:9
```

<a id="illustration-characters-16"></a>
### 74. 안경을 쓴 축제 분위기의 점묘화 해파리 캐리커처

작성자 [@Shinebynous](https://x.com/Shinebynous) · 1:1 · **[▶ APIKO에서 실행](https://apiko.app/ko/seedream-5-5-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-seedream-5.5-prompts&utm_content=illustration-characters-16#illustration-characters-16)** · [원본 게시물](https://x.com/Shinebynous/status/2123418518762717435)

<a href="https://apiko.app/ko/seedream-5-5-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-seedream-5.5-prompts&utm_content=illustration-characters-16#illustration-characters-16"><img src="https://media.apiko.app/prompts/seedream-5-5-prompts/illustration-characters-16.webp" width="480" alt="안경을 쓴 축제 분위기의 점묘화 해파리 캐리커처 – Seedream 5.5"></a>

**프롬프트:**

```text
Spectacles festive jellyfish dot-art caricature
```

<a id="illustration-characters-17"></a>
### 75. 과슈 화풍의 몽골 소녀 궁수 전신 캐릭터 디자인

작성자 [@MayorKingAI](https://x.com/MayorKingAI) · 2:3 · **[▶ APIKO에서 실행](https://apiko.app/ko/seedream-5-5-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-seedream-5.5-prompts&utm_content=illustration-characters-17#illustration-characters-17)** · [원본 게시물](https://x.com/MayorKingAI/status/2125204360309121239)

<a href="https://apiko.app/ko/seedream-5-5-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-seedream-5.5-prompts&utm_content=illustration-characters-17#illustration-characters-17"><img src="https://media.apiko.app/prompts/seedream-5-5-prompts/illustration-characters-17.webp" width="320" alt="과슈 화풍의 몽골 소녀 궁수 전신 캐릭터 디자인 – Seedream 5.5"></a>

> 📎 이 예시는 참조 이미지를 직접 올려야 합니다.

**프롬프트:**

```text
Full body three-quarter view, 15-year-old Mongolian girl drawing a short recurved horn bow, arrow pulled to her cheek, focused narrowed eyes, two long black braids, wind-reddened cheeks, traditional rounded felt hat and thick fur trim, embroidered sheepskin coat, felt boots, long leather glove on right arm, quiver at hip, realistic proportions, hand painted 2D painterly character design, gouache texture, visible brushstrokes, cinematic animated film style, isolated on pure white background --ar 2:3 --hd
```

<a id="faq"></a>
## ❓ 자주 묻는 질문

<details>
<summary><b>모두 정말 Seedream 5.5 결과인가요?</b></summary>

네. 카드마다 ByteDance Seed의 Seedream 5.5 페이지, BytePlus의 Seedream 5.5 문서, 또는 그 이미지 옆에 Seedream 5.5라고 적은 크리에이터 게시물이나 글에서 가져왔습니다. 모델 비교 게시물은 Seedream 5.5로 표시된 이미지만 썼습니다.

</details>

<details>
<summary><b>이 프롬프트를 써도 되나요?</b></summary>

프롬프트는 복사, 수정, 실행할 수 있습니다. 결과 이미지는 표시된 출처의 것이므로 재사용 전에 원문을 확인하세요.

</details>

<details>
<summary><b>투명 PNG는 어떻게 만드나요?</b></summary>

프롬프트에 투명할 영역을 적고 Background를 transparent, 출력 형식을 PNG로 설정하세요. API에서는 background: "transparent", output_format: "png"입니다.

</details>

<details>
<summary><b>Seedream 5.5가 지원하는 크기와 비율은?</b></summary>

비율 10가지(1:1, 4:3, 3:4, 16:9, 9:16, 3:2, 2:3, 21:9, 2:1, 1:2), 해상도 1K, 1.5K, 2K, 요청당 참고 이미지 최대 10장입니다.

</details>

<details>
<summary><b>코드에서 Seedream 5.5를 호출하려면?</b></summary>

APIKO API 키로 POST /v1/images/generations에 프롬프트를 보내고 model을 "seedream-5.5"로 지정합니다. 필드는 API 문서에, 현재 가격은 모델 페이지에 있습니다.

</details>


<a id="related"></a>
## 🔗 관련 링크

- [Seedream 5.5 프롬프트 · apiko.app](https://apiko.app/ko/seedream-5-5-prompts?utm_source=github&utm_medium=related&utm_campaign=awesome-seedream-5.5-prompts)
- [Seedream 5.5](https://apiko.app/ko/models/seedream-5.5?utm_source=github&utm_medium=related&utm_campaign=awesome-seedream-5.5-prompts)
- [Seedream 5.0 Pro](https://apiko.app/ko/models/doubao-seedream-5-0-pro?utm_source=github&utm_medium=related&utm_campaign=awesome-seedream-5.5-prompts)
- [Nano Banana 2.1 프롬프트](https://apiko.app/ko/nano-banana-2-1-prompts?utm_source=github&utm_medium=related&utm_campaign=awesome-seedream-5.5-prompts)
- [GPT Image 2.6 프롬프트](https://apiko.app/ko/gpt-image-2-6-prompts?utm_source=github&utm_medium=related&utm_campaign=awesome-seedream-5.5-prompts)
- [APIKO API 코드 예시](https://github.com/tong0619453646-dev/apiko-ai-api-examples)

**다른 프롬프트 모음**

- [Awesome Kling 4.5 Prompts](https://github.com/tong0619453646-dev/awesome-kling-4.5-prompts/blob/main/README_ko.md)
- [Awesome HappyWan Prompts](https://github.com/tong0619453646-dev/awesome-happywan-prompts/blob/main/README_ko.md)
- [Awesome Seedance 2.5 Prompts](https://github.com/tong0619453646-dev/awesome-seedance-2.5-prompts/blob/main/README_ko.md)
- [Awesome Seedance 2.0 Prompts](https://github.com/tong0619453646-dev/awesome-seedance-2.0-prompts/blob/main/README_ko.md)
- [Awesome Kling 4.0 Prompts](https://github.com/tong0619453646-dev/awesome-kling-4.0-prompts/blob/main/README_ko.md)
- [Awesome GPT Image 2.6 Prompts](https://github.com/tong0619453646-dev/awesome-gpt-image-2.6-prompts/blob/main/README_ko.md)
- [Awesome Nano Banana 2.1 Prompts](https://github.com/tong0619453646-dev/awesome-nano-banana-2.1-prompts/blob/main/README_ko.md)
- [Awesome GPT Image 2.5 Prompts](https://github.com/tong0619453646-dev/awesome-gpt-image-2.5-prompts/blob/main/README_ko.md)
- [Awesome GPT Image 2 Prompts](https://github.com/tong0619453646-dev/awesome-gpt-image-2-prompts/blob/main/README_ko.md)
- [Awesome Claude Opus 5.5 Video Prompts](https://github.com/tong0619453646-dev/awesome-claude-opus-5.5-video-prompts/blob/main/README_ko.md)
- [Awesome Claude Fable 5.2 Video Prompts](https://github.com/tong0619453646-dev/awesome-claude-fable-5.2-video-prompts/blob/main/README_ko.md)
- [Awesome Wan 3.0 Prompts](https://github.com/tong0619453646-dev/awesome-wan-3.0-prompts/blob/main/README_ko.md)

<a id="license"></a>
## 📄 라이선스와 출처

프롬프트와 결과물의 권리는 각 카드에 표시된 출처에 있습니다: ByteDance Seed(Seedream 5.5 모델 페이지), BytePlus ModelArk(Seedream 5.5 문서), 그리고 게시물이나 글에 Seedream 5.5로 만들었다고 밝힌 크리에이터. 카드마다 원문으로 연결됩니다. 제목, 설명, 번역, 빌드 스크립트는 [CC BY 4.0](LICENSE)으로 배포합니다.

이 목록이 도움이 됐다면 ⭐ 를 눌러 다른 사람도 찾을 수 있게 해 주세요.
