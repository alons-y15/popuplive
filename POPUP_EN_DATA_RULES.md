# 팝업라이브 글로벌(영어) 사이트 — 팝업 데이터 작성 규칙

이 문서는 팝업라이브 글로벌 사이트에 들어가는 팝업 JSON을 작성·수정할 때 따르는 규칙이다.
작성한 데이터는 최종적으로 강현이 확인한 뒤 반영된다.

- 대상 파일: `[popup_store_en.json]`
- 형식: 팝업 객체의 배열(JSON array), UTF-8

---

## 1. 필드 목록

### 필수 필드

| 필드 | 타입 | 규칙 | 예시 |
|---|---|---|---|
| `id` | string | 영문 소문자, 숫자, 하이픈만 사용. 브랜드-연도-시작월-지역 순으로 작성. 한 번 정하면 절대 바꾸지 않는다(상세 페이지 URL로 쓰임). 파일 안에서 중복 금지. | `"ccsakura-cafe-2026"` |
| `title` | string | 영어 팝업명. 아래 "3. 표기 규칙" 참고. | `"Cardcaptor Sakura Collab Café"` |
| `start` | string | 시작일. `YYYY-MM-DD` 형식만 허용. | `"2026-11-11"` |
| `end` | string | 종료일. `YYYY-MM-DD` 형식만 허용. `start`보다 빠를 수 없다. | `"2026-11-29"` |
| `city` | string | 아래 허용 목록 중 하나만, 철자·대소문자 그대로. | `"Seoul"` |
| `area` | string | 동네·상권 이름(영어). 아래 "3. 표기 규칙" 참고. | `"Seongsu"` |
| `venue` | string | 장소명(영어). 건물·매장·전시장 이름. | `"MUSINSA Space Seoul Forest"` |
| `address_ko` | string | 한국어 도로명 주소 원문. 지도 검색에 그대로 쓰이므로 번역·축약하지 않는다. | `"서울 성동구 서울숲2길 43"` |
| `description` | string | 영어 설명. 아래 "4. 설명 작성 규칙" 참고. | |

### 선택 필드 (확인된 정보가 있을 때만 넣는다)

| 필드 | 타입 | 규칙 | 예시 |
|---|---|---|---|
| `title_ko` | string | 한국어 공식 팝업명. | `"카드캡터 사쿠라 콜라보 카페"` |
| `address_en` | string | 영어 주소. 확실하지 않으면 넣지 않는다(없으면 사이트가 `address_ko`를 표시함). | `"43 Seoulsup 2-gil, Seongdong-gu, Seoul"` |
| `lat` | number | 위도. 소수점 4자리 이상. 따옴표 없이 숫자로. | `37.5447` |
| `lng` | number | 경도. 소수점 4자리 이상. 따옴표 없이 숫자로. | `127.0438` |
| `official_url` | string | 공식 안내 페이지(브랜드 공지, 공식 SNS 게시물 등). `https://`로 시작. 공식 안내 페이지가 없으면 해당 팝업의 네이버 플레이스 모바일 URL(`https://m.place.naver.com/...`, PC URL 아님)을 쓴다. 공식 페이지가 여러 개면 SNS를 우선한다. | `"https://..."` |
| `hours` | string | 운영시간. 24시간제, `HH:MM–HH:MM`. 요일별로 다르면 짧게 영어로 적는다. | `"10:30–20:30"` |

### 넣지 않는 필드

- `status`, `D-day`, "ending soon" 같은 상태 값: 사이트가 `start`/`end`로 매일 자동 계산한다. 데이터에 적으면 날짜가 지나도 값이 남는다.
- `place` 같은 조합 값("Seongsu, Seoul"): 사이트가 `area` + `city`로 만든다.
- 위 목록에 없는 새 필드: 필요하면 추가하지 말고 강현에게 먼저 제안한다.

---

## 2. `city` 허용 목록

```
Seoul, Busan, Daegu, Incheon, Daejeon, Gwangju, Ulsan, Gyeonggi, Gangwon, Jeju
```

- 이 목록 밖의 지역 팝업이 있으면 추가하지 말고 강현에게 먼저 묻는다.
- 경기도 소재 도시(예: 수원, 성남)는 `"Gyeonggi"`로 적고, 도시 이름은 `area`에 적는다.

---

## 3. 표기 규칙

### `title`
- 브랜드의 공식 영문 표기가 있으면 그대로 쓴다(대소문자 포함). 예: `MUSINSA`, `KFC`.
- 공식 영문 표기를 확인하지 못했으면 「국어의 로마자 표기법」에 따라 옮기고, 그 사실을 커밋 메시지나 PR 설명에 적는다.
- 끝에 `Pop-up`을 붙이는 형식으로 통일한다. 예: `"Hwahae Pop-up"`, `"BREATHER Seongsu Pop-up"`.
- 콜라보는 `×`(곱하기 기호)로 잇는다. 예: `"Medicube × Forever Cherry Pop-up"`.
- 이모지, 따옴표 장식, 홍보 문구(`"Don't miss!"` 등)는 넣지 않는다.

### `area`
- 외국인이 지도·검색에서 실제로 쓰는 동네 이름을 쓴다. 구 이름보다 상권 이름을 우선한다.
  - 예: `Seongsu`, `Hongdae`, `Myeong-dong`, `Apgujeong`, `Itaewon`, `Gangnam`, `Jamsil`, `Yeouido`
- 같은 동네는 항상 같은 철자로 쓴다. 한 번 쓴 표기를 바꾸지 않는다(예: `Myeong-dong`과 `Myeongdong`을 섞지 않는다).
- 서울 외 지역은 시·군·구 이름을 쓴다. 예: `Haeundae`, `Chuncheon`.

---

## 4. `description` 작성 규칙

- 영어로 1~3문장, 300자 이내.
- 무엇을 하는 팝업인지, 무엇을 볼 수 있거나 받을 수 있는지를 사실 위주로 쓴다.
- 예약 필수, 입장 마감, 휴무일처럼 방문 전에 알아야 하는 조건이 있으면 반드시 포함한다.
- 출처의 문장을 그대로 번역해 붙이지 말고 새로 쓴다.
- 확인되지 않은 내용(가격, 사은품, 운영시간 등)은 쓰지 않는다.
- 과장 표현(`"amazing"`, `"must-visit"`)과 이모지는 쓰지 않는다.

---

## 5. 날짜 규칙

- 모든 날짜는 한국 시간 기준이다.
- 상시 운영처럼 종료일이 발표되지 않은 팝업은 넣지 않는다. 넣어야 한다고 판단되면 강현에게 먼저 묻는다.
- 일정이 바뀌면 같은 `id`의 `start`/`end`만 고친다. 새 항목을 만들지 않는다.
- 종료된 팝업의 처리: `[일단 그대로 유지 (26.11.28 기준 - 변경되면 고지할게요.(에이든))]`

---

## 6. 제출 전 체크리스트

- [ ] JSON 문법 오류가 없다(쉼표, 따옴표, 괄호).
- [ ] 모든 항목에 필수 필드 9개가 있다.
- [ ] `id`가 파일 안에서 중복되지 않고, 기존 항목의 `id`를 바꾸지 않았다.
- [ ] `start`, `end`가 `YYYY-MM-DD` 형식이고 `end`가 `start`와 같거나 늦다.
- [ ] `city`가 허용 목록 철자와 정확히 같다.
- [ ] `area` 표기가 기존 항목과 일치한다.
- [ ] `address_ko`가 한국어 원문 주소다.
- [ ] `lat`, `lng`를 넣었다면 따옴표 없는 숫자다.
- [ ] 목록에 없는 필드를 추가하지 않았다.

---

## 7. 예시

```json
[
  {
    "id": "ccsakura-cafe-2026",
    "title": "Cardcaptor Sakura Collab Café",
    "title_ko": "카드캡터 사쿠라 콜라보 카페",
    "start": "2026-11-11",
    "end": "2026-11-29",
    "city": "Seoul",
    "area": "Seongsu",
    "venue": "MUSINSA Space Seoul Forest",
    "address_ko": "서울 성동구 서울숲2길 43",
    "address_en": "43 Seoulsup 2-gil, Seongdong-gu, Seoul",
    "description": "A Sakura and Tomoyo tea party collab café with six character-inspired drinks and original merch from Japan. Every order comes with a free coaster and postcard."
  }
]
```
