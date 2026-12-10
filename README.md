# 공강 제로 (Gongang Zero)

**공강 제로는 숭실대학교 주변과 서울에서 공강 시간에 즐길 전시, 팝업, 공연·축제, 영화를 찾는 대학생용 웹앱입니다.**

다음 수업까지 두 시간이 비었을 때, 여러 사이트를 오가며 행사 위치와 운영시간을 확인하는 데도 시간이 듭니다. 공강 제로는 서울의 문화 활동을 한곳에 모아, 비어 있는 시간과 예산에 맞는 후보를 빠르게 찾을 수 있도록 만든 8조 팀 프로젝트입니다.

![공강 제로 실행 화면. 오늘 날짜와 공강 시간, 지역, 예산을 확인하는 검색 폼](docs/screenshots/home.png)

## 주요 기능

- **공강에 맞는 활동 찾기** · 한국시간 기준 오늘의 공강 시작·종료 시간을 입력하면 행사와 시설의 방문 가능 시간대를 보여줍니다.
- **지역과 예산으로 좁히기** · 숭실대 주변 6개 자치구, 서울 전체, 또는 원하는 자치구 한 곳을 선택해 조회할 수 있습니다. 활동 유형과 예산으로 결과를 좁히고, **무료만 보기**를 켜면 무료로 확인된 활동만 표시합니다.
- **행사와 영화 정보 확인하기** · 행사 카드에는 장소, 운영시간, 방문 가능 시간, 요금, 공식 안내 링크가 표시됩니다. 영화 메뉴에서는 최근 일별 박스오피스 순위와 제공되는 러닝타임을 확인할 수 있으며, 실제 상영 회차는 상세 화면의 극장 시간표 링크에서 확인할 수 있습니다.
- **관심 활동 모아보기** · 카드의 북마크를 누르면 **저장한 활동**에 추가됩니다. 같은 브라우저에서 새로고침하거나 다시 접속해도 저장 목록을 볼 수 있습니다.

### 문화시설 검색 화면

![갤러리, 관악문화원, 국립국악원의 방문 가능 시간과 요금이 표시된 문화시설 카드](docs/screenshots/cultural-venues.png)

![노들섬 라이브하우스, 라움아트센터, 별마당도서관 등이 표시된 문화시설 검색 결과](docs/screenshots/cultural-venues-more.png)

### 전시·공연·영화 카드 예시

![공강 제로 검색 결과. 전시, 공연, 영화 카드에 방문 가능 시간과 가격, 공식 안내 링크가 보이는 예시 화면](docs/screenshots/search-results.png)

*검색 결과 화면은 로컬에서 앱을 실행하고 예시 데이터로 촬영했습니다. 실시간 목록은 조회 조건과 제공처 데이터에 따라 달라집니다.*

## 로컬에서 실행하기

Node.js 22 이상이 필요합니다. 저장소를 내려받은 뒤 `server.mjs`가 있는 폴더에서 실행합니다.

1. `.env.example`을 복사해 `.env.local`을 만듭니다. 이미 `.env.local`이 있으면 이 단계는 건너뜁니다.

   ```bash
   # macOS · Linux
   cp .env.example .env.local
   ```

   ```powershell
   # Windows PowerShell
   Copy-Item .env.example .env.local
   ```

2. 조회하려는 데이터의 API 키를 발급받아 `.env.local`에 입력합니다. 키가 하나면 해당 데이터부터 조회할 수 있습니다.

   | 환경변수 | 조회 데이터 | 키 발급처 |
   | --- | --- | --- |
   | `TOUR_API_KEY` | 서울의 문화행사, 문화시설, 레저시설 | [한국관광공사 TourAPI](https://www.data.go.kr/data/15101578/openapi.do) |
   | `KOBIS_API_KEY` | 일별 박스오피스와 영화 상세 정보 | [영화진흥위원회 KOBIS Open API](https://www.kobis.or.kr/kobisopenapi/homepg/main/main.do) |

3. 아래 명령을 실행하고 브라우저에서 로컬 화면을 엽니다. API 키를 변경했다면 서버를 재시작합니다. [공강 제로 로컬 화면](http://127.0.0.1:3000)

   ```sh
   npm run dev
   ```

**브라우저에서 확인하기** · **문화행사** 메뉴에서 공강 시간에 `13:00`–`16:00`을 입력하고 지역을 **용산구**로 선택합니다. 지역을 고르면 바로 조회하며, 조건에 맞는 활동이 있으면 용산구 카드에 **방문 가능** 시간대가 표시됩니다. **무료만 보기**를 켜면 무료로 확인된 카드만 남습니다. 카드의 북마크를 누른 뒤 **저장한 활동**에서 같은 활동을 확인할 수 있습니다.

## 기술 스택과 구조

화면은 순수 **HTML·CSS·JavaScript**로 구성했습니다. 브라우저는 `/api/`를 호출하고, **Vercel Node.js 서버리스 함수**가 외부 API 데이터를 화면용 형식으로 변환합니다. 로컬에서도 같은 API 함수를 사용하며 별도의 패키지 설치나 프론트엔드 빌드가 필요 없습니다.

| 경로 | 역할 |
| --- | --- |
| `public/` | 검색 화면, 결과 카드, 필터와 브라우저 저장 |
| `api/events.js`, `api/movies.js` | 문화 활동 추천과 영화 정보 API |
| `lib/` | 외부 API 조회, 일정 비교, 데이터 변환 |
| `server.mjs`, `vercel.json` | 로컬 실행 서버와 Vercel 배포 설정 |

자동 테스트는 `npm test`로 실행합니다. 프로젝트의 기획과 범위는 기획서에서 확인할 수 있습니다. [프로젝트 기획서](PRD.md)

<details>
<summary>배포 및 API 연동 문서</summary>

### Vercel 배포

1. GitHub 저장소를 Vercel로 가져옵니다. 프로젝트 루트를 `vercel.json`이 있는 폴더로 지정하고 **Framework Preset**은 **Other**를 선택합니다. 출력 폴더 `public/`은 설정 파일에 지정되어 있습니다.
2. Vercel의 **Environment Variables**에 `TOUR_API_KEY`와 `KOBIS_API_KEY`를 등록하고 배포합니다. 키를 변경하면 다시 배포합니다. 로컬의 `.env.local`은 Git에서 제외됩니다.

### 공강 추천 API

```http
GET /api/events?startTime=12:00&endTime=14:00
```

- 시각은 `HH:mm` 형식입니다. `date`는 생략하거나 한국시간 기준 오늘을 `YYYY-MM-DD` 형식으로 보냅니다.
- `scope=nearby`는 동작구·관악구·서초구·영등포구·용산구·강남구를, `scope=seoul`은 서울 전체를 조회합니다. 자치구 하나를 조회하려면 `scope=district`와 `district=용산구`처럼 자치구 이름을 함께 보냅니다. API의 기본값 `scope=auto`는 주변 검색이 정상적으로 끝나고 결과가 0건이면 서울 전체로 넓힙니다.
- 응답의 `status`는 `ok`, `empty`, `partial`, `error` 중 하나입니다. `scope`와 `districts`로 검색 범위를 확인합니다. `retryScope`가 있으면 같은 조건으로 다시 조회할 수 있으며, 자치구 검색은 같은 `district`를 보냅니다. `items`의 `schedule`에 운영시간 또는 회차와 방문 가능 구간이 담깁니다.
- 날짜만 보내는 요청은 기존 행사 목록 응답을 사용합니다. 다른 오리진에서 추천 API를 호출할 때는 `FRONTEND_ORIGIN`을 설정합니다. 행사 목록은 검색일 이전 365일 안에 시작한 행사까지 조회하며, 시설은 TourAPI의 문화시설 코드 `14`와 레포츠 코드 `28`을 사용합니다. [TourAPI 추천 요구사항](docs/tourapi-prd.md)

### 영화 API 자료

- [용산 CGV 웹 연동·호출 예제](integrations/cgv-yongsan/README.md)
- [Cloudflare Workers API 소스와 운영 안내](integrations/cgv-yongsan/worker/README.md)
- [KOBIS 주간·주말 박스오피스 API 가이드](integrations/kobis/KOBIS_주간주말_박스오피스_API.md)
- [KOBIS 웹 클라이언트와 서버 키 설정](integrations/kobis/README.md)

</details>
