# CES Archive (시안 2차: 구글 시트 5,097건 적용)

**us.aving.net의 CES 기사 전체를 CES 행사 연도별로** 보여주는 사이트입니다.
DB 없이 JSON 파일만 쓰고, 기사 5,000건 이상이어도 필요한 파일만 나눠 읽도록 만들었습니다.

## 바로 보기
JSON을 `fetch`로 읽기 때문에 **index.html 더블클릭으로는 열리지 않습니다.** (GIF와 다른 점)
- VS Code **Live Server** → index.html 우클릭 → *Open with Live Server*
- 또는 이 폴더에서 `python -m http.server 8000` 실행 → http://localhost:8000

## 파일 구조
```
CES/
├─ index.html            페이지 뼈대
├─ assets/home.css       디자인 기본(색 · 글꼴 변수, 헤더 · 푸터) + 홈 화면 (블랙 · 크림슨 #e11d48 · Archivo 폰트)
├─ assets/pages.css      기본 초기화 · 영상 팝업 · 목록 화면 · 기사 화면
├─ assets/app.js         화면 그리는 스크립트
├─ data/                 ← tools/build_data.py 가 자동으로 만드는 폴더 (직접 고치지 않음)
│  ├─ meta.json          갱신 시각, 연도별·태그별 건수
│  ├─ search.json        전체 색인 (제목·날짜·연도·썸네일) → 홈, 검색, 메뉴에 사용
│  ├─ list-2026.json     연도별 목록 + 요약 → 그 연도 화면을 열 때만 읽음
│  └─ body/12345.json    기사 본문 → 기사를 열 때만 읽음 (없으면 요약 + 원문 링크)
├─ source/               ← 기사 목록 파일을 넣는 곳 (ces_sheet.txt = 구글 시트 내보내기, 5,097건)
└─ tools/build_data.py   엑셀 → data/ 변환 스크립트 (인터넷 접속 안 함)
```

## 메뉴
| 메뉴 | 주소 | 분류 기준 (제목에서 자동) |
|---|---|---|
| Latest | `#latest` | 전체, 날짜순 |
| Video | `#video`, `#video-2015` | YouTube 주소가 있는 기사 (팝업 재생) |
| Innovation Awards | `#tag-awards` | "Innovation Award", "Best of Innovation", "Honoree" |
| Pavilions | `#tag-pavilion` | "Pavilion" |
| CES Unveiled | `#tag-unveiled` | "Unveiled" |
| Interviews | `#tag-interview` | "Interview" |
| News by Year | `#year-2026` 등 | 행사 연도 (아래 규칙) |

**행사 연도**: 구글 시트의 시트 이름("CES 2026")을 그대로 씁니다. 시트에 넣은 기사는 제목에 CES가 없어도 모두 들어갑니다.
(시트 이름에 연도가 없는 파일일 때만: 제목의 "CES 2026" → 없으면 9~12월 기사는 다음 해로 계산, 제목에 대문자 `CES` 단어가 있는 기사만 사용)

**이미지**: 대표이미지 열 → 없으면 YouTube 썸네일 → 둘 다 없으면 "CES 2011" 같은 연도 글자.
**홈 사이드바 Most Read**: 최신 연도 기사 중 조회수 순.

## 데이터 갱신
1. 구글 시트를 고친 뒤 **파일 → 다운로드 → Microsoft Excel(.xlsx)** 로 받아 `source/` 폴더에 넣기 (가장 최근 파일을 자동으로 읽음, 모든 시트를 읽음)
2. CES 폴더에서 실행: `python tools/build_data.py` (처음 한 번은 `pip install openpyxl`)
3. 열 이름을 못 찾으면 현재 열을 알려 줍니다 → `build_data.py`의 `COLS`에 이름 추가

### 대표이미지·요약·본문 채우기 (보충 파일)
관리자 페이지 엑셀에 대표이미지·본문 열이 있으면, 목록 파일 뒤에 이어서 지정하세요.
같은 기사번호끼리 이미지·요약·본문만 채워 넣습니다 (기사 목록과 연도는 구글 시트 기준 그대로).
```
python tools/build_data.py source/ces_sheet.xlsx source/관리자엑셀.xlsx
```
본문이 들어가면 `data/body/`에 기사별 파일이 생기고, 사이트 안에서 기사 전문을 읽을 수 있습니다.

## 배포
GIF와 같은 방식(GitHub `tec-create/aving-ces` + Vercel `aving-ces`)입니다. 자세한 순서는 **배포가이드.md** 를 보세요.
`.vercelignore`로 `source/`, `tools/`, README, 쓰지 않는 로고는 사이트에 올라가지 않게 했습니다.

## 주의
- 사이트와 변환 스크립트는 에이빙 서버에 접속하지 않습니다. 썸네일·요약(`source/thumbs.json`)은 2026-10-27에 기사당 1.5초 간격으로 한 번 모아 둔 것이고, 새 기사의 사진은 관리자 엑셀(대표이미지 열)로 채우는 걸 권장합니다 (IP 차단 위험).
- 모든 화면이 같은 헤더 · 푸터(`home.css`)를 씁니다. 목록 화면은 검은 제목 띠(제목 · 설명 · 연도 칩) 아래 종이색 목록, 기사 화면은 본문 + 오른쪽 "More from CES" 상자입니다 (`pages.css`). 홈 화면 내용은 `app.js` 의 `home()`, 애니메이션은 `homeInit()` 에 있습니다.
- 로고: **AVING@CES** — AVING 오렌지 `#ff6601` · 흰 @ (바닥선 정렬) · CES 남색 `#3355d6`. 페이지 포인트 색은 `home.css` 의 `--h-coral: #e11d48` (크림슨).
  - 헤더 · 푸터 (모든 화면): 워드마크 `assets/logo-mark-at-dark.png` 하나를 같이 씀. 푸터는 그 아래 포인트색 선 · CES DISCOVERY HUB · 숫자 줄 · 고지 문구를 텍스트로 붙여 왼쪽 정렬.
  - 공유 이미지: `assets/og-image.png` (1200×630, 같은 묶음). 바꾸면 `index.html` 의 `og:image` 주소 끝 `?v=` 숫자를 올려 SNS 캐시를 갱신.
  - 예전 로고(`logo-aving-ces-*.png`, `logo-mark-*.png`)와 예전 목록 화면용 묶음 로고(`logo-header.png`)는 보관용으로 남겨 둠 (지금은 쓰지 않음).
- CES® 로고는 CTA 상표라 사용하지 않았습니다.

## 매일 자동 업데이트 (GitHub Actions)
`.github/workflows/daily-update.yml` 이 **매일 06:47(한국 시간)** GitHub 서버에서 실행됩니다. PC를 켜 둘 필요가 없습니다.
1. `tools/update_latest.py` 가 us.aving.net 에서 "CES" 검색 목록을 읽고, 지난번 확인한 기사번호(`source/auto/state.json`)보다 새 기사를 하나씩 엽니다 (요청 간격 2초, 403/429 면 즉시 중단).
2. 제목에 CES 가 있거나, 본문에 "CES 2027" 처럼 현재 최신 CES 이상 연도가 나오면 CES 기사로 판정해
   `source/auto/articles.json`(목록)과 `source/bodies/ces_body_auto.json`(본문)에 추가합니다.
3. 새 기사가 있으면 `tools/build_data.py` 로 `data/` 를 다시 만들고 main 에 커밋 → Vercel 이 자동 배포합니다.

- 바로 실행: GitHub 저장소 → **Actions** → *Daily CES update* → **Run workflow**
- 실행 결과·추가된 기사 목록: Actions 의 각 실행 기록 → *Find new CES articles* 단계
- 제목이 COMEUP, MWC 처럼 다른 행사 이름으로 시작하는 기사는 넣지 않습니다. 행사 이름은 `tools/update_latest.py` 의 `OTHER_EVENTS` 목록에 추가합니다.
- 자동으로 잘못 들어간 기사는 `source/auto/articles.json` 에서 그 줄을 지우고 `python tools/build_data.py` 후 커밋하면 됩니다.
- 자동 추가분은 구글 시트와 따로 보관하므로, 시트를 다시 내려받아 `source/` 에 넣어도 사라지지 않습니다.
- 봇이 매일 커밋하므로 **PC에서 작업하기 전에 항상 `git pull`** 을 먼저 하세요.
- `vercel.json` 의 `ignoreCommand`: `source/`, `tools/`, `.github/`, README 만 바뀐 커밋은 Vercel 이 배포를 건너뜁니다.
