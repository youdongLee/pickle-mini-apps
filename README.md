# 피클 미니앱 모음 (Pickle Mini-Apps)

피클 미니앱 스토어에 공개된 무료 미니앱 4종을 한곳에서 소개하는 랜딩 페이지입니다.
피클 앱 없이 브라우저에서 바로 체험할 수 있습니다.

> **라이브 사이트:** https://youdonglee.github.io/pickle-mini-apps/

## 미니앱 4종

| 미니앱 | 카테고리 | 바로 체험하기 |
| --- | --- | --- |
| **영양제 조합 체크** | 건강 | https://pickle.com/m/mo4sak32x80Lwdu2EXSDXg |
| **직구 살림템 20** | 쇼핑 | https://pickle.com/m/SBN8v5gQVNwUmJFC1AImEA |
| **2026 연말정산 카드 계산기** | 금융 | https://pickle.com/m/R-fWW67mYci4HrQKgU83IA |
| **혜택 D-Day 보드** | 라이프스타일 | https://pickle.com/m/deSZDcuOakZrlcsIxRUlaQ |

### 한 줄 소개

- **영양제 조합 체크** — 먹는 영양제의 성분 중복·상한 초과·흡수 궁합을 한눈에 점검하는 오프라인 체크 도구
- **직구 살림템 20** — 실생활에서 검증된 직구 살림·정리·생활 꿀템 20가지를 사진과 함께 모아 둔 큐레이션 보드
- **2026 연말정산 카드 계산기** — 총급여와 카드 사용액만 넣으면 2026년 귀속 신용·체크카드 소득공제 한도와 남은 소비 전략을 바로 계산
- **혜택 D-Day 보드** — 설문·퀴즈·체험단·이벤트 마감을 한곳에 모으고, 비로그인 응모·일괄 응모까지 피클에게 맡기는 보드

## 구성 파일

| 파일 | 설명 |
| --- | --- |
| `index.html` | 랜딩 페이지 (라이트·다크 모드, FAQ, JSON-LD `ItemList` 구조화 데이터) |
| `og.png` | Open Graph / Twitter Card 대표 이미지 (1200×630) |
| `robots.txt` | 검색엔진 크롤링 허용 및 `sitemap.xml` 안내 |
| `sitemap.xml` | 사이트맵 (`lastmod` 2026-12-23) |
| `.nojekyll` | GitHub Pages 정적 파일 그대로 서빙 |
| `README.md` | 이 문서 |

## 검색엔진 색인 안내

- **Google Search Console** — `https://search.google.com/search-console`에서 URL 접두어 `https://youdonglee.github.io/pickle-mini-apps/`로 속성을 추가하고 `sitemap.xml`을 제출하면 색인이 빨라집니다.
- **네이버 서치어드바이저** — `https://searchadvisor.naver.com`에서 사이트 등록 후 `sitemap.xml`을 제출하면 네이버 검색 노출에 도움이 됩니다.
- 두 방법 모두 선택 사항이며, 공개 페이지이므로 시간이 지나면 검색엔진이 자동으로 수집하기도 합니다.

## 기술 메모

- 외부 폰트·스크립트·트래커 없이 단일 HTML + 인라인 CSS로 동작합니다.
- `prefers-color-scheme`으로 라이트·다크 테마를 자동 전환합니다.
- 개인정보 수집 없음.

## 배포 메모

- GitHub Pages는 **`gh-pages` 브랜치 루트(`/`)** 에서 서빙됩니다 (2026-12-23 활성화, `main`과 내용 동일).
- 내용을 고칠 때는 `main`과 `gh-pages` 두 브랜치에 같은 커밋을 push하세요: `git push origin main && git push -f origin main:gh-pages`
- 저장소 설정 **Settings → Pages → Build and deployment**에서 Source를 `main` / `/ (root)`로 바꾸면 앞으로는 `main`만 push해도 됩니다.
