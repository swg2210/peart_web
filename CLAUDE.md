# peart_web - jinho.kim Portfolio

## Project Overview
사진작가 jinho.kim의 포트폴리오 웹사이트. 순수 HTML/CSS/JS + data.json 기반 정적 사이트.

## Tech Stack
- HTML/CSS/JS only (no framework)
- data.json: 모든 카테고리/사진 데이터 관리
- Cloudinary: 이미지/영상 업로드 (admin.html에서 사용, cloud: dw0q5sxc6)
- Python HTTP server: 로컬 개발 (`python3 -m http.server 3000`)
- Vercel 배포: https://pro-five-lovat.vercel.app/
- GitHub: https://github.com/swg2210/peart_web (gh CLI 인증 완료)

## File Structure
```
index.html       # 메인 사이트 (모든 뷰 포함)
index-white.html # 화이트 버전
admin.html       # 관리자 패널 (data.json CRUD)
data.json        # 카테고리/사진 데이터
api/config.js         # Cloudinary 설정
api/save-data.js      # 데이터 저장 API
api/poster-inquiry.js # 포스터 문의 이메일 발송 (Resend API)
images/          # 로컬 이미지 파일들 (테스트용, 8~16MB 원본)
film/            # 영상 파일 (로컬 테스트용, .gitignore 권장)
CLAUDE.md        # 이 파일
```

## Architecture & Key Concepts

### 카테고리 타입 시스템 (data.json의 subcategory.type)
- **없음 (default)**: 풀스크린 슬라이더 갤러리 (Personal 카테고리 등)
- **"split"**: 좌측 대표사진 + 우측 CSS columns masonry 썸네일 그리드 (Wedding)
- **"grid"**: yosigo.es 스타일 3열 프로젝트 그리드 (Interior) → 프로젝트 클릭 시 가로 스크롤 상세 뷰 (jonathanbertin.com 참고)

### JS 데이터 맵 (index.html 내)
- `subDataMap`: catId → [subName, ...]
- `subInfoMap`: subName → { title, subtitle, type }
- `catPhotosMap`: subName → [photoSrc, ...]
- `gridDataMap`: catId → sub (type=grid인 서브카테고리)
- `splitDataMap`: subName → { projects: [...], allPhotos: [...] } (type=split)

### 이미지 최적화 시스템
- `optimizeImg(src, opts)`: Cloudinary URL에 변환 파라미터 자동 삽입
  - 풀사이즈: `f_auto,q_auto,w_2000` (원본 8MB → ~380KB)
  - 썸네일: `f_auto,q_auto,w_600`
  - 로컬 이미지(`./images/`)는 변환 안 함
- **주의**: `img.dataset.originalSrc`에 원본 URL, `img.dataset.lazySrc`에 최적화 URL 저장
  - enterPhotoMode에서 사진 매칭 시 반드시 `originalSrc`로 매칭해야 함
  - lazySrc로 매칭하면 최적화 파라미터 때문에 매칭 실패함 (이전 버그)

### Lazy Loading
- **메인 슬라이더 (allPhotos 226장)**:
  - 초기 로드: 첫 사진 즉시 + 앞뒤 8장 프리로드 (PRELOAD_RANGE = 8)
  - 스크롤 시: goTo()에서 다음 사진 src 즉시 세팅 + preloadAround() 호출
  - enterPhotoMode(): 해당 카테고리 사진 전체 즉시 src 세팅
- **웨딩 split 썸네일**: IntersectionObserver (root: #split-thumbs, rootMargin: 200px)

### 뷰 모드
- `galleryMode`: 기본 슬라이더 갤러리 (타이틀 트랜지션 → 포토모드)
- `gridViewMode`: Interior 3열 그리드
- `projectDetailMode`: Interior 프로젝트 가로 스크롤 상세 뷰 (history.pushState로 뒤로가기 지원)
- `splitViewMode`: Wedding split 뷰
- `aboutOverlay`: About 페이지 오버레이 (`#about-overlay`, 셔터 블레이드 인트로 → 텍스트 콘텐츠)

### 네비게이션 플로우
1. 상위 카테고리 클릭 → 하위 카테고리 리스트 표시 + 첫 번째 서브 자동 오픈
2. 서브카테고리 type에 따라 적절한 뷰 자동 진입
3. `bindSubLinks()`: 하위 카테고리 링크 클릭 시 type별 분기 처리
4. grid/split 뷰 열려있을 때 빈 공간 클릭해도 메인으로 안 돌아감
5. sub-list z-index: 101 (grid/split 뷰 위에 표시)
6. jinho.kim 로고 클릭 → 모든 뷰 닫고 메인으로 복귀
7. Commercial sub-list는 가로 배치 (.horizontal), Personal은 세로 유지

### Admin Panel
- 기본 타입 (Personal 등): 사진 업로드/삭제/순서변경 + 타이틀/서브타이틀 편집
- grid 타입 (Interior): `renderGridSubEditor` — Nav 이름 편집 + 프로젝트 추가/삭제, 프로젝트별 사진 관리
- split 타입 (Wedding): `renderSplitSubEditor` — Nav 이름 편집 + 사진 업로드/삭제, 첫 사진이 대표사진

## Current State (2026-04-18)

### Commercial 카테고리
- **Wedding** (type: split):
  - PC: 대표사진 + CSS columns masonry (기존 유지)
  - 모바일: 가로 스크롤 포스터 → 클릭 시 가로 스크롤 상세 (줌인 트랜지션)
  - data.json: `projects` 배열 구조 (`{ name, coverPhoto, photos }`)
  - PC split 뷰는 projects의 allPhotos를 합쳐서 표시
- **Interior** (type: grid):
  - PC: 3열 프로젝트 그리드 → 프로젝트 클릭 시 가로 스크롤 상세 뷰
  - 모바일: 웨딩과 동일한 가로 스크롤 포스터 → 클릭 시 가로 스크롤 상세

### Personal 카테고리
- Seoul KR, ISLAND, Copenhagen DK, Malmö SE, Berlin DE, Berlin Bauhaus
- 어드민에서 실제 사진 등록 완료 (Cloudinary URL)

### About 페이지 (2026-04-12 이후 추가)
- data.json에 `{ id: "about", type: "about" }` 카테고리 추가
- index.html `#about-overlay` + `#about-content` + 셔터 블레이드 인트로 (`.shutter-blade.top/.bottom`, `closing` 클래스로 애니메이션)
- 처음엔 셔터 인트로 버전 → 담백한 텍스트 버전 → 최종: 셔터 인트로 + 한/영 텍스트 + 타이포그래피 개선
- 한국어/영어 bilingual 텍스트
- 2026-12-17: 사진 인트로(about-profile.jpeg + 셔터) 제거 → 텍스트 바로 표시. 검은 Contact(인스타) 버튼 제거 → 하단에 `contact / peartstudio@naver.com / 01094614699` 텍스트(메일·전화 링크)
- 2026-12-17 (2차): 한/영 소개글 전면 교체(사진과 영상 언급 추가), 서명 "김진호 — jinho.kim" 삭제, contact 블록 확대·진하게(라벨 1.05rem #555 / 본문 0.9rem #222), 위 여백 96px
- 2026-12-17 (3차): 인사 문단 바로 뒤에 작가 이력 2문단 추가(비전공·'사진작가' 이름이 여전히 부끄러움·잡지 스트릿 사진으로 시작·여러 일을 거쳐 지금은 업으로). 한/영 모두
- 2026-12-17 (4차): 소개글 최종본으로 전면 교체 — 비전공 고백, 패션 잡지사 스트릿 사진으로 시작, 대학 졸업 후 여러 일, 상업(컨퍼런스·행사 스케치·인테리어)·웨딩 + "제 카메라는 거리에 나설 때", 자연·여행 단락 추가, 마지막 단락 '믿습니다.' 뒤 <br> 줄바꿈. 한/영 모두
- 2026-12-17 (6차): 연락처 전화번호 국제 표기로 변경 — 표시 `+82 10-9461-4699`, 링크 `tel:+821094614699`
- 2026-12-17 (7차): 마지막 줄 교체 — "제 작업이 잠시나마 편안하고 기분 좋은 찰나가 되었으면 좋겠습니다." / "I hope my work can be, even briefly, a calm and pleasant moment for you."
- 2026-12-17 (5차): 문장 수정 "인테리어 등 여러 상업 업무와 웨딩 업무를 하고 있지만". 상단 메뉴 순서 About → Personal → Commercial (data.json categories 배열 순서로 결정, about을 맨 앞으로 이동)

### 카테고리/서브카테고리 On/Off 토글
- data.json 카테고리/서브에 `visible: false` 필드 (없으면 기본 true)
- admin.html에 `.vis-toggle` 스위치 UI (28x16 슬라이더)
- 메인 사이트는 `visible !== false`인 것만 렌더

### 메인 allPhotos 정리 (2026-04-13 이후)
- 메인 페이지는 카테고리에 등록된 사진은 제외, 메인 전용 사진만 노출
- 중복 235장 제거 → 메인 전용 217장 유지

### 모바일 세로 스와이프 사진 전환
- `touchmove`에서 `touchAccumX` + `touchAccumY` 둘 다 처리
- 위로 쓸면 다음 사진, 아래로 쓸면 이전 (가로/세로 모두 지원)
- galleryMode/projectDetailMode/gridViewMode/splitViewMode에서는 비활성

### 사진 캡처 방지
- `document.addEventListener('contextmenu', e => e.preventDefault())` — 우클릭/길게 누르기 메뉴 차단
- `user-select: none`, `-webkit-user-select: none` 전역 적용

### 모바일 최적화 (2026-04-09 적용 완료)
- stage `top: 90px, bottom: 36px`로 헤더/카테고리/카운터 영역 확보
- `.photo` max-height: `calc(100vh - 90px - 56px)`
- `overscroll-behavior: none` + viewport `maximum-scale=1` (iOS 바운스 방지)
- `#mobile-sub-bar` z-index 300, top 동적 위치
- 모든 스크롤 영역 스크롤바 숨김 (`scrollbar-width: none` + `::-webkit-scrollbar`)
- 카운터 모바일 위치 조정 (`bottom: 12px, right: 20px`)
- 카테고리 전환 시 모든 뷰(split/grid/projectDetail) 닫기
- 상세 뷰에서 같은 카테고리 클릭해도 다시 열리도록 토글 로직 수정

### Admin Panel
- 기본 타입 (Personal 등): 사진 업로드/삭제/순서변경 + 타이틀/서브타이틀 편집
- grid 타입 (Interior): `renderGridSubEditor` — Nav 이름 편집 + 프로젝트 추가/삭제, 프로젝트별 사진 관리
- split 타입 (Wedding): `renderSplitSubEditor` — projects 배열 기반 관리 완료 (2026-04-12, commit 4b60df7). 프로젝트 추가/삭제 + 프로젝트별 사진 관리, 사진 삭제 시 프로젝트 접힘 방지
- **메인 사진 관리**: 사이드바 최상단 "메인 사진" 항목 — allPhotos 업로드/삭제/순서변경
- **하위 카테고리 드래그 순서 변경**: `.sub-row` 드래그 앤 드롭 (commit ce462c4)
- **On/Off 토글**: 카테고리/서브카테고리별 visible 토글 스위치

### Get Poster 문의 기능 (2026-04-09 추가)
- `#bottom-bar`: 카운터 + Get Poster 버튼을 하나로 묶은 하단 고정 바
- **Get Poster 버튼**: PC — 검정 배경 라운드 필 버튼 / 모바일 — 동일 스타일
- **문의 폼 모달** (`#poster-modal`):
  - z-index 90 (헤더 100 아래) → 헤더/카테고리 항상 위에 표시
  - 모달 열리면 헤더 우측 Contact → ✕ 전환, 닫으면 복원
  - `history.pushState({ view: 'poster' })` → 뒤로가기 시 모달만 닫힘
  - 자동 채워지는 정보: 현재 사진 썸네일 (originalSrc → optimizeImg w:600)
  - 입력 필드: 이름*, 연락처*, 사이즈*(A4/A3/A2 + 가격), 요청사항
  - Submit → `api/poster-inquiry.js` POST 호출
  - UI: 흰색 배경 모달 + 회색(`#f3f3f3`) 주문서 박스 + 하단 플로팅 Submit
- **api/poster-inquiry.js**: Resend REST API로 이메일 발송 (환경변수: `RESEND_API_KEY`, `NOTIFY_EMAIL`)
- **bottom-bar 페이드인**: 초기 로드 시 0.8초 후 페이드인, enterGallery에서 숨김 → enterPhotoMode에서 페이드인

### 켄 번즈 효과
- `.photo.active`에 `animation: kenburns 4s ease-in-out forwards` (scale 1 → 1.02)
- PC/모바일 공통 적용
- `transition: opacity 0.4s ease`로 사진 전환도 부드럽게

### 갤러리 타이틀 노출 시간 (2026-04-10)
- 기존 2초 → 0.7초로 단축 (commit 04589f7)
- 너무 길어서 사진으로 넘어가는 리듬이 느린 문제 해결

## Commercial 프로젝트 (2026-12-17 교체)
- 예시 Project 01~06 → 실제 작업 5개로 교체 (원본: 외장하드 Extreme Pro, 각 폴더 '클로드용…')
  - Project 01 - Fond Coffee (28장) / 02 - Note Coffee House (36장, 중복 _DSC6698-3 제외) / 03 - SiOrêve (초전카페, 17장) / 04 - Dongyang Katsu (마산 동양카츠, 32장) / 05 - Material Studio (메테리얼스튜디오 66장 중 겹치는 구도 빼고 30장 선별)
- **2026-12-17 2차 추가 (외장하드 One Touch, '클로드' 폴더들)**: Project 06~29 — DA Dosan, Hwadain, 1779(경주), Nothing Written, Misa540 Rock Bowling Club, Elder Franc Jinju/Busan/Jinju Insa(체인 연속), odiD(오디드펜션), Hutto(칠암 후토), Rainbow Pension Espresso(3장만 — 안쪽 클로드/클로드 8장은 호텔상상과 동일 파일이라 제외), Parc, Junjo Brewery(메인.jpg 대표), Motte Coffee, ARC, Shining Shore, Nats Coffee, Anoc, Innerwave Coffee, Miso Kitchen/Miso Kitchen Daegu(체인 연속), Cheongryang, Kametori, SNPE
  - Personal에 'Supungseok Museum, KR'(수풍석뮤지엄 17장) 추가
  - 미처리: 남해 쏠비치(클로드남해리조트 폴더 비어 있음 — 대표사진은 'sol beach' 간판 사진으로 요청됨), 칭코·noircoffee('클로드' 폴더 없음)
  - 업로드는 연결된 맥(device_bash)에서 리사이즈+ImageKit 업로드를 150초 단위로 나눠 실행 (백그라운드 프로세스는 호출 종료 시 죽음)
- 이름 규칙: "Project NN - 영문 가게명" (지역명 제외, 간판 표기 따름)
- 업로드: 긴 변 3000px·q88로 리사이즈 → ImageKit `/commercial` 폴더 (서명은 /api/imagekit-auth). 사진 순서는 원본 폴더 순서
- **상세 뷰 세로 스크롤로 변경 (2026-12-17)**: 프로젝트 클릭 시 가로 스크롤 → PC·모바일 모두 세로 스크롤. `.project-scroll` flex-column + overflow-y:auto, PC 최대폭 1200px·세로사진 max-height calc(100vh-200px), 모바일 폭 100%. 로딩 전 `.pending` 3:2 회색 자리표시. 휠은 기본 세로 스크롤(가로 변환 제거), ↑↓/←→/PageUp/Down/스페이스로 이동, 카운터는 scrollTop 기준
- 이 작업 환경에서 ImageKit 업로드하려면 claude.ai 설정 > 기능 > 허용된 웹사이트에 `*.imagekit.io`, `pro-five-lovat.vercel.app` 필요 (추가 완료)

## 임시 숨김 (Temporarily Hidden)
- **Wedding 카테고리** — 2026-12-17 사용자 요청으로 숨김. 사진/데이터는 그대로 보존.
  - 방법: data.json `categories[id="wedding"]`에 `"visible": false`
  - 다시 열기: 해당 줄 삭제(또는 `true`) 후 push, 또는 어드민 Wedding 카테고리 On/Off 토글 켜고 저장
  - 사용자가 "웨딩 다시 열어줘"라고 하면 위 방법으로 복구

## Pending Work
- [ ] **Resend 설정** — Vercel 대시보드에 `RESEND_API_KEY`, `NOTIFY_EMAIL` 환경변수 등록 (resend.com 가입 → API 키 발급)
- [ ] **포스터 가격 확정** — 현재 임시 가격 (A4 ₩30,000 / A3 ₩50,000 / A2 ₩80,000), 작가님 확정 후 수정
- [ ] **포스터 문의 어드민 확인** — 이메일 외 어드민에서 문의 내역 리스트 확인 기능 (선택)
- [ ] **사진 캡션 기능** — allPhotos를 객체 배열({src, title, desc})로 변환, 하단 제목/설명 표시 (작업 시작했으나 원복됨)
- [ ] **Film 뷰** — type "film" 영화관 스타일 영상 뷰. Cloudinary 유료 전환 필요 (255MB 영상, 무료 100MB 제한)
- [ ] Film 어드민 관리 UI 구현
- [ ] **Safe Area** — 아이폰 노치/홈 인디케이터 대응 (`env(safe-area-inset-*)`)
- [ ] **터치 타겟** — 네비/버튼 등 44px 미달
- [ ] Gallery 타이틀 — 600px 이하 추가 축소
- [ ] Landscape 대응
- [ ] hover → active 전환
- [ ] 렌더링 속도 추가 개선

## Completed (이전 Pending에서 완료 이관)
- [x] **admin.html 웨딩 프로젝트 관리 UI** → 2026-04-12 완료 (commit 4b60df7)
- [x] **어드민 하위 카테고리 드래그 순서 변경** → 완료 (commit ce462c4)
- [x] **프로젝트 상세 뷰 서브카테고리 전환 버그 수정** → 완료 (commit a78ef7b)
- [x] **카테고리/서브카테고리 On/Off 토글** → 완료 (commit cd1bde1)
- [x] **모바일 세로 스와이프 사진 전환** → 완료 (commit 85004fd)
- [x] **사진 캡처 방지 (우클릭/user-select)** → 완료 (commit 85004fd)
- [x] **About 페이지** → 완료 (commit 3304fc8)

## Design Reference
- yosigo.es/commercial/ : Interior 그리드 레이아웃 참고
- jonathanbertin.com/commissioned/discipline : 프로젝트 상세 가로 스크롤 참고 (네이티브 overflow-x: auto, JS 스크롤 변환 X)
- 핀터레스트 스타일 masonry : Wedding split 뷰 참고

## Dev Notes
- 로컬에서 file:// 프로토콜로 열면 fetch가 CORS로 막힘 → 반드시 HTTP 서버 사용
- `python3 -m http.server 3000` 후 http://localhost:3000 접속
- 작업 전 항상 사용자 컨펌 받고 진행할 것
- Vercel은 GitHub main push 시 자동 배포
- images/ 폴더 원본은 8~16MB씩 (테스트용), 실서비스는 Cloudinary URL 사용
- git push 시 `export PATH="/opt/homebrew/bin:$PATH"` 필요할 수 있음
- Xcode 시뮬레이터: `sudo xcode-select -s /Applications/Xcode.app/Contents/Developer` 필요, iOS 런타임 별도 다운로드
- 시뮬레이터에서 터치 스와이프 안 먹힐 수 있음 — 인터랙션은 실기기에서 테스트

## Known Pitfalls
1. **optimizeImg + URL 매칭**: Cloudinary URL에 최적화 파라미터 삽입 시 원본 URL과 달라짐 → 매칭은 반드시 originalSrc 사용
2. **CSS Grid vs CSS Columns**: 불규칙 높이 사진은 CSS Grid로 하면 행 간 여백 불균일 → CSS columns 사용
3. **nav isGridCat 분기**: 상위 카테고리 클릭 시 type별로 바로 뷰를 여는 게 아니라, 항상 서브리스트 표시 후 첫 번째 서브의 type에 따라 분기
4. **bindSubLinks 호출 타이밍**: 서브리스트 렌더 후 반드시 bindSubLinks 호출해야 클릭 이벤트 바인딩됨
5. **lazy loading과 enterPhotoMode**: 카테고리 진입 시 해당 사진 전체 src 즉시 세팅 (async/await 방식은 setTimeout 콜백에서 동작 안 함)
6. **가로 스크롤은 네이티브로** (프로젝트 상세는 2026-12-17부터 세로 스크롤): JS로 deltaY→scrollLeft 강제 변환하면 부자연스러움 → overflow-x: auto 사용. 단, 마우스 휠(상하→가로)은 deltaY > deltaX 조건으로 JS 변환 필요
7. **sub-list 가로/세로**: Commercial(grid/split 타입 포함)은 .horizontal 클래스로 가로 배치, Personal은 세로 유지
8. **CSS display:none → transition 불가**: fade 효과 필요 시 opacity + pointer-events로 처리
9. **뷰 전환 시 다른 뷰 닫기**: 새 뷰 열 때 반드시 다른 모든 뷰 닫아야 함
10. **position: absolute 자식은 부모 padding 무시**: stage에 padding 줘도 .photo에 안 먹힘 → stage의 inset(top/bottom)을 직접 조정해야 함
11. **iOS 좌우 바운스**: `overscroll-behavior: none` + viewport `maximum-scale=1, user-scalable=no`로 방지
12. **const 중복 선언**: JS에서 같은 스코프에 `const` 변수를 두 번 선언하면 전체 스크립트가 죽음 (isMobile 중복 사례)
13. **모바일 카테고리 전환**: 상세 뷰에서 카테고리 클릭 시 `wasInDetail` 플래그로 토글 닫힘 방지해야 함. 안 그러면 같은 카테고리 클릭 시 닫히기만 함
14. **모바일 split/grid 뷰 구조**: PC와 모바일이 완전히 다른 UI. `isMobile()` 분기로 PC는 기존 뷰, 모바일은 가로 스크롤 포스터 사용. HTML에 `#split-mobile-gallery`, `#grid-mobile-gallery` 별도 컨테이너
15. **스크롤바 숨김**: iOS Safari에서 가로 스크롤 시 스크롤바 보임 → `scrollbar-width: none` + `::-webkit-scrollbar { display: none }` 둘 다 필요
16. **모달 z-index와 헤더**: 모달을 헤더 위(z-index 500)에 두면 네비게이션 불가. 헤더(100) 아래(90)에 두고 헤더 우측만 Contact↔✕ 전환하는 게 자연스러움
17. **history.pushState 중첩**: poster 모달 + projectDetail 등 여러 뷰가 pushState를 쓸 때, popstate에서 현재 어떤 뷰가 열려있는지 순서대로 체크해야 함 (poster → projectDetail 순)
18. **bottom-bar 페이드인**: 사진 로드 전에 카운터가 보이면 어색함. 초기엔 display:none + setTimeout 후 opacity 페이드인. 카테고리 전환 시에도 enterGallery에서 숨기고 enterPhotoMode에서 페이드인
19. **Vercel serverless에서 npm 없이 외부 API 호출**: package.json 없이도 fetch()로 REST API 호출 가능 (Resend, SendGrid 등). npm 패키지 불필요
20. **켄 번즈 효과 강도**: scale 1.08은 너무 과함, 1.02가 "의식적으로 인지 못하지만 살아있는 느낌". 시간도 10~15초는 길고 4초가 적당
