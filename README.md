# 맑음이 · AI 비서실 현황판

김경준 님의 하루(오늘·내일 일정, 핵심 마감, 자동 실행 루틴, 적립·블로그·경품 내역, 확인 대기 항목)를
휴대폰 홈 화면에서 앱처럼 보는 PWA 대시보드입니다.

- 정적 파일만으로 동작합니다. 빌드 과정이 없습니다.
- 화면은 `data.json` 하나를 읽어 그립니다. **현황을 갱신할 때는 `data.json`만 바꾸면 됩니다.**
- 따뜻한 크림톤 한 가지 테마. 맑음이 브리핑 → 비서실 일러스트 → 4칸 요약 → 탭(일정 / 마감·루틴 / 적립·응모 / 확인·대기 / 날씨·이슈) 순서입니다.
- 새로고침 버튼이 `data.json`을 캐시 없이 다시 불러옵니다.
- 일정·마감·확인 항목은 **행을 누르면 완료 체크**됩니다. 체크하면 초록 톤 + 취소선으로 바뀌고, 다시 누르면 풀립니다. 체크 상태는 이 기기 브라우저(`localStorage`)에만 저장되므로 기기 간 동기화는 되지 않습니다. 상단의 `완료 숨기기`·`체크 초기화` 버튼으로 정리할 수 있습니다.
- 저장 키: `pickle.dash.checks.v1`(체크), `pickle.dash.hideDone.v1`(완료 숨김). 체크는 30일이 지나면 자동으로 정리됩니다.

## 🐶 방석 위 말티즈

- `office.png`에는 강아지가 없고, 말티즈는 `maltese.png`(투명 PNG)로 방석 위에 `%` 좌표(`left 67.9% / top 61.6% / width 14.85%`)로 얹습니다. 부모 `.office-frame`이 `position: relative` + `aspect-ratio: 1/1`이라 화면 폭이 달라져도 방석 위치를 벗어나지 않습니다.
- 평소에는 `@keyframes dogBreathe`로 4.6초 주기 숨쉬기 + 고개 까딱임(`transform-origin: 50% 100%`).
- 말티즈를 누르면 `dogHop`으로 폴짝 튀고 `🤍`·`🐾`가 떠올랐다 사라집니다(터치 시 짧은 진동). `prefers-reduced-motion`에서는 애니메이션이 꺼집니다.

## 🌤️ 날씨·이슈 탭

- **내 위치 날씨** — 버튼을 누르거나 위치 권한이 이미 허용돼 있으면 브라우저 위치로 Open-Meteo 실시간 기온·체감·습도·풍속·강수확률을 불러오고, BigDataCloud 역지오코딩으로 동 이름을 표시합니다. 권한이 없으면 충주 호암동 좌표(`36.9569, 127.9396`) 기준으로 불러오고, 네트워크 오류 시 `data.json`의 `trends_weather.weather` 값을 보여 줍니다.
- 미세먼지·내일 예보는 `data.json`에 저장된 값(Apple Weather·AirKorea 기준)이며, 카드 아래에 출처 링크를 답니다.
- **오늘의 실시간 키워드** — `trends_weather.keywords` 8개를 순위 칩으로 보여 주고, 누르면 한 줄 요약이 아래에 바뀝니다.
- **오늘 핫한 뉴스·이슈** — `trends_weather.hot_news`를 분류 태그(국제·사회·경제·안전·스레드·인스타)와 함께 카드로 보여 줍니다. 주요 보도 뉴스 뒤에 그날 화제가 된 스레드·인스타 이슈를 붙입니다.

## 🏖️ 연차 누적 사용 카드

- `📅 일정` 탭의 오늘·내일 일정 카드 바로 아래에 붙습니다. 2027년 1월 1일부터 시작합니다.
- 큰 숫자는 총 사용 일수(`total_days`, 예: `0일` · `1.5일` · `2.25일`), 아래 세 칸은 `연차`(1회 1일)·`반차`(1회 0.5일)·`반반차`(1회 0.25일) 누적 횟수입니다. 1회 이상 쓴 칸은 노란 톤으로 강조됩니다.
- `items`가 비어 있으면 `note`(자동 집계 안내)를, 항목이 있으면 날짜·제목·일수를 최신순으로 보여 줍니다.
- 값은 매일 07:00 자동 갱신(`📊 AI 비서 현황판 자동 업데이트`)이 구글 캘린더에서 `연차`·`반차`·`반반차` 제목의 일정을 세어 채웁니다. 캘린더에 일정을 넣기만 하면 다음 날 아침 현황판에 반영됩니다.

## 파일 구성

| 파일 | 역할 |
| --- | --- |
| `index.html` | 현황판 화면 (HTML + CSS + 렌더 스크립트) |
| `data.json` | 표시할 모든 내용. 이 파일만 갱신하면 화면이 바뀝니다. |
| `office.png` | 중앙에 들어가는 아이소메트릭 비서실 일러스트 (강아지 방석·간식·식기만 있고 강아지는 없음) |
| `maltese.png` | 방석 위에 겹쳐 놓는 말티즈 캐릭터 (투명 배경 PNG, 숨쉬기 애니메이션·터치 반응) |
| `manifest.json` | PWA 설치 정보 (이름, 아이콘, 테마 색, standalone 표시) |
| `sw.js` | 오프라인 셸 캐시. `data.json`은 항상 네트워크 우선 (`index.html`을 고치면 `CACHE` 이름을 올려 주세요 — 현재 `pickle-dashboard-v7`). 그림 파일을 바꾸면 `index.html`·`sw.js`의 `?v=6`도 같이 올려야 폰에 바로 반영됩니다. |
| `icon.svg`, `icons/*.png` | 홈 화면 아이콘 (192/512/maskable/180) |
| `netlify.toml` | Netlify 배포 설정 (`data.json` 무캐시 헤더) |

## Netlify 연결 (최초 1회)

1. https://app.netlify.com/start 접속 → GitHub 로그인
2. `kikijuny2-afk/pickle-dashboard` 저장소 선택 (권한 요청 시 해당 저장소만 허용)
3. 설정값
   - Build command: *(비워 둠)*
   - Publish directory: `.`
4. Deploy 누르면 `https://<사이트이름>.netlify.app` 주소가 나옵니다.
   이후 이 저장소에 푸시할 때마다 자동 재배포됩니다.

## 홈 화면에 추가 (갤럭시)

1. Chrome 또는 삼성 인터넷으로 배포 주소를 엽니다.
2. 메뉴(⋮) → **홈 화면에 추가** (Chrome은 "앱 설치"로 표시될 수 있음)
3. 홈 화면의 초록 스파클 아이콘을 누르면 주소창 없는 앱 화면으로 열립니다.

## `data.json` 갱신 규칙

`meta.updated_at`, `meta.updated_label`을 실제 갱신 시각으로 바꾸고 아래 배열을 고치면 됩니다.

- `summary` — 상단 요약 4칸 (`label`, `value`, `unit`, `hint`)
- `today`, `tomorrow` — 일정 (`time`, `title`, `tag` / `highlight`)
- `deadlines` — `dday`, `date`, `title`, `note`, `level`(`critical`/`high`/`normal`), `tag`
- `routines` — `emoji`, `name`, `schedule`, `last`, `next`, `status`(`정상`/`대기`)
- `activity.points`, `activity.blog[]`, `activity.prizes[]`
- `pending` — `title`, `detail`, `owner`(`맑음이`/`경준 님`), `tag`
- `leave_usage` — `year`, `note`, `total_days`, `annual_count`, `half_count`, `quarter_count`, `items[]`(`date`, `title`, `days`)
- `trends_weather` — `updated`, `weather`(현재·체감·습도·풍속·최고/최저·`dust`·`tomorrow`·`sources`), `keywords[]`(`rank`, `keyword`, `summary`), `hot_news[]`(`tag`, `title`, `summary`)

체크 상태는 `data.json`에 쓰지 않습니다(화면에서만 저장). 표시되는 항목을 아예 빼려면 `data.json`에서 지우면 됩니다.

## 개인정보

전화번호, 집 주소, 계정 비밀번호, 카드·계좌번호는 넣지 않습니다. 이름·일정·금액 요약만 표시합니다.
저장소는 private이며, Netlify 사이트 주소를 아는 사람만 볼 수 있으니 공유 범위에 주의하세요.
