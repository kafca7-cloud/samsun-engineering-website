# SAMSUN 삼선엔지니어링 홈페이지 (www.samsuneng.co.kr)

정적 HTML 사이트. **빌드 단계 없음** — 저장소 루트의 파일이 그대로 배포됩니다 (Vercel, `main` 푸시 시 자동 배포).

## 구조

```
index.html                 메인 (유일하게 상단 드롭다운 네비·푸터를 자체 보유)
services/<slug>/index.html 사업분야 상세 9종 (sales, maintenance, diagnostics, fire-pump, marine, construction, rental, mro) + services/index.html 허브
products/                  CAT 라인업, in-house/ 자체 제작 제품, in-house/ss-svc-32cx/
about/                     performance, clients, tech, certifications
resources/                 notice/ (posts.json + 글별 html), library/ (files.json), faq.html
contact/, privacy/
img/                       이미지 (main/, marine/, fire-pump/, products/, certifications/ …)
files/library/             자료실 PDF
sitemap.xml, robots.txt, vercel.json (보안 헤더·CSP·301 리다이렉트)
_reference/components/     참고용 공통 블록 스니펫 (헤더·CTA·모바일 문의바·푸터·디자인 토큰). 배포 제외(.vercelignore)
_reference/tools/          build-product-table.js — 메인 제품 검색표 <tbody>를 PRODUCT_DATA로 미리 채우는 SEO 스크립트 (제품 모델 변경 시 `node _reference/tools/build-product-table.js`)
```

> 2026-10 이전에는 `src/` 템플릿을 `node build.js`로 루트에 생성하는 구조였으나, src가 루트보다 뒤처져 빌드 시 최신 내용이 덮어써지는 사고가 있어 **루트 단일 관리**로 전환했습니다. `src/`·`build.js`는 삭제됨 (git 이력에는 남아 있음).

## 작업 규칙

- **페이지 추가**: 가장 비슷한 기존 페이지를 복사해 수정. 서브페이지는 모두 자기완결형(CSS·푸터 인라인)이라 공통 블록을 바꿀 때는 전 페이지 일괄 치환 필요 → `grep -rl '<footer class="site-footer"' --include='*.html' .` 식으로 대상 확인 후 스크립트로 치환.
- **공지 추가**: ① `resources/notice/2026-05-19-website-renewal.html`을 복사해 `YYYY-MM-DD-slug.html`로 저장하고 title·description·canonical·og:url·본문·CTA 수정 ② `resources/notice/posts.json`에 항목 추가(날짜 내림차순) ③ `sitemap.xml`에 `<url>` 추가 ④ `<head>`의 BreadcrumbList JSON-LD 제목·URL 수정. 게시 날짜는 **실제 사건 날짜** 기준.
- **이미지**: 1,000~1,920px, webp 우선(사진 100~200KB 목표), 파일명은 영문 키워드(`cat-fire-pump-diesel-engine-overhaul.webp`), `alt`에 한글 키워드. 원본 대용량 JPG는 올리지 않음.
- **메타**: 모든 페이지에 title / description / canonical / og:* / twitter:card / BreadcrumbList. og:image는 기본 `/og-image.jpg`(1200×630), 해상 페이지는 전용 `/img/marine/og-marine.jpg`.
- **URL 변경 시**: 내부 링크 전체 치환 + `vercel.json` redirects에 301 추가 + sitemap 갱신.
- **회사 정보 변경 시**(주소·전화·대표): 푸터가 전 페이지에 인라인이라 `grep -rn '좌수영로 919' --include='*.html' .` 로 대상 확인 후 일괄 치환.

## 톤 가이드 (사용 금지 표현)

완전 · 완벽 · 100% · 무조건 · 최고 · 최저 · 보장 · 업계최고 · 동급최고 · 크게 향상 · 문제없습니다
→ "그대로 유지", "향상", "확보 가능", "적합", "대응 가능" 등으로. 영문 표기는 SAMSUN, HAEIN.

## 주의

- `vercel.json`의 CSP가 `script-src 'self'`라 **외부 스크립트(지도 위젯·분석 도구 등)는 CSP를 먼저 열어야** 동작합니다.
- 자격증 등 개인정보가 담긴 원본 PDF는 올리지 않음 — 블러·워터마크 처리한 썸네일만 사용.
- 주소 표기는 2026.07.01 행정통합에 따라 "전남광주통합특별시 여수시 좌수영로 919". 과거 등록기관 표기("전라남도지사 등록 2025.05.30")는 사실 기록이라 유지.

## 영문 페이지 (/en/)
- `en/index.html` 한 페이지(회사소개·해상 서비스·실적·문의). 문의 채널은 이메일만 표기.
- 한·영 연결: 메인·해상 페이지 `<head>`의 hreflang, 전체 네비 우측 "EN" 링크, `/en/`의 "한국어" 버튼.
- 회사 영문 표기: **SAMSUN Engineering Co., Ltd** (주소: 919 Jwasuyeong-ro, Yeosu, Jeonnam, Republic of Korea 59635).
- `samsuneng.com` / `www.samsuneng.com` 은 `vercel.json` redirects 로 `https://www.samsuneng.co.kr/en/` 301 이동.
  → 동작하려면 Vercel 프로젝트 Settings → Domains 에 두 도메인을 추가하고 DNS(A/CNAME)를 Vercel로 향하게 해야 함.
- 영문 페이지 글꼴: `/fonts/` 자체 호스팅 (본문 Inter 400·500·600·700, 제목 Barlow 700·800, 라틴 서브셋 woff2, SIL OFL — `fonts/LICENSE-OFL.txt`).
  외부 CDN을 쓰지 않으므로 CSP(`font-src 'self'`) 변경 불필요. 한글 페이지는 기존대로 시스템 글꼴.

## 글꼴
- 한글 페이지 26개: Pretendard 웹폰트(jsDelivr 동적 서브셋, `pretendard-dynamic-subset.min.css`)를 `<head>`에서 로드. CSS 글꼴 스택의 'Pretendard'가 실제로 적용됨.
  CSP의 style-src/font-src에 cdn.jsdelivr.net 허용되어 있음. 새 페이지를 만들 때도 같은 `<link>` 두 줄을 넣을 것.
- 제품 페이지(/products/): 모델 카드 16개는 정적 HTML(검색엔진 색인용)이며, 카테고리·검색 조작 시에만 JS가 다시 그림.
  모델 추가·수정 시 `PRODUCT_DATA`(JS)와 정적 카드·사양표(details)·ItemList JSON-LD를 함께 갱신해야 함.
- 사이트맵 lastmod는 각 페이지의 마지막 커밋 날짜 기준. 페이지를 고치면 해당 lastmod도 갱신할 것.

## AEO/GEO (AI 검색 대응)
- `llms.txt`: 회사 사실·주요 페이지 요약(AI용). 주소·연락처·자격·임대 조건이 바뀌면 함께 갱신.
- 메인 LocalBusiness(`#organization`)에 주소·전화·이메일·영업시간·sameAs(네이버 플레이스·카카오맵) 포함. 서비스 페이지 provider는 같은 `@id`로 연결.
- 서비스 페이지 상단 `.key-facts`(핵심 요약)와 FAQ는 사실 문장만. 변경 시 FAQ JSON-LD(FAQPage)와 화면 항목·건수를 함께 수정.
- 외부 일치(NAP): 네이버 플레이스·카카오맵·구글 비즈니스의 회사명·주소·전화를 홈페이지와 동일하게 유지.

## 표기 규칙 (2026-12 정비)
- **회신 시간 문구**: "문의하신 내용은 담당자가 검토하여 영업일 기준 24시간 이내에 회신드립니다." 한 문장으로 통일. 쓰이는 곳은 `/contact/`의 폼 머리말(`.reply-note`)·접수 버튼 옆(`.form-note`)·접수 완료 메시지와 메인 문의 배너, 모두 네 곳. 바꿀 때는 네 곳을 함께 수정. ("24시간 긴급 대응"은 출동 체계 문구로 별개)
- **주요 실적(`/about/performance/`)**: 연도 제목은 모든 연도에 "주요 프로젝트"만 적는다(연도 전체에 '진행 중'을 붙이지 않음). 진행 여부는 행의 상태 칸에서 `status-badge done`(완료) / `status-badge ongoing`(진행 중)으로 표시. 작업 명칭은 "오버홀"(O/H 표기 안 씀), 고객사는 공식 명칭(한국서부발전·한국바스프 등). 같은 프로젝트가 `/services/maintenance/` 대표 프로젝트에도 있으므로 함께 수정.
- **기술교육·자격(`/about/tech/`)**: CAT 기술교육 이수(단위 "건")와 국가기술자격 보유(단위 "종")를 카드 안에서 따로 묶는다(`.qual-group`). 하단 현황의 수치(이수 건수 합계·이수 인원, 자격 종류·보유 인원)는 카드 내용을 집계한 값이므로, 인력·이수증·자격이 바뀌면 카드의 건/종 배지와 합계를 함께 고칠 것. 기업 인증·면허는 중복해 싣지 않고 `/about/certifications/`로 링크.

## 자료실 (`/resources/library/`)
- **자료 추가**: PDF를 `files/library/`에 넣고 `resources/library/files.json`에 항목을 추가(title·category·description·url·type·size·date·published). 목록은 date 최신순으로 표시.
- **분류**: 회사 소개서 · 제품 카탈로그 · 기술 자료 · 인증서. `category` 값은 버튼의 `data-cat`과 글자가 같아야 함("기술 자료"는 띄어 씀).
- **빈 분류 숨김**: 자료가 한 건도 없는 분류 버튼은 스크립트가 숨기고, 자료가 생기면 다시 보여 줌. HTML의 `hidden` 속성은 불러오기 전 깜박임을 막는 기본값이라, 그 분류에 자료를 올리면 `hidden`도 지워 두는 것이 좋음(지우지 않아도 동작).
- **CAT Connect 항목표**(`cat-connect-monitoring-parameters.pdf`): HAEIN의 CAT Connect 안내 자료를 기준으로 삼선 양식으로 만든 자료. 프로모션(무료 적용)·비용·QR은 넣지 않음. HAEIN 원본 팜플렛은 사이트에 올리지 않음. 등급 내용이 바뀌면 이 PDF와 `/services/maintenance/`의 CAT Connect 섹션 표·항목을 함께 수정. 편집용 원본은 `_reference/library-src/cat-connect-monitoring-parameters/`(배포 제외).

## 머리글(상단 메뉴) 폭
- 머리글 안쪽 폭(하위 페이지 `nav#mainNav .nav-inner`, 메인 `.nav-inner`)은 **전 페이지 1280px 고정**(하위 페이지 배치 기준, 2026-12-16 결정). 본문 폭 변수 `--max-w`(메인 1440px, 하위 페이지 1280px)와 묶지 말 것 — 묶으면 화면이 1280px보다 넓을 때 페이지를 옮길 때마다 로고·회사명·메뉴 위치가 달라짐.
- 그래서 메인 페이지는 본문(1440px)이 머리글(1280px)보다 넓음. 넓은 화면에서 로고가 본문 시작선보다 80px 안쪽에 놓이는 것은 의도된 배치.
- 새 페이지는 기존 하위 페이지의 `nav-shared v2` 블록을 그대로 복사해서 쓸 것(`_reference/components/header-sub.html`은 예전 구조).
- 영문 페이지(`/en/`)는 로고 크기·회사명 표기가 달라 머리글 폭(왼쪽 시작 위치)만 맞춰 둠.

## 공지사항 (`/resources/notice/`)
- **글 추가**: 가장 최근 글의 html을 복사해 제목·설명·canonical·og·breadcrumb·본문을 바꾸고, `posts.json` 맨 위에 항목 추가, `sitemap.xml`에 URL 추가. 목록은 date 최신순.
- **날짜(date·파일 이름)**: 행사·사실이 있었던 날 기준(전기공사업 등록 글 2025-05-30, 계전협의회 기술세미나 글 2026-12-10). sitemap의 lastmod에는 실제 게시·수정일을 적음.
- **사진**: `img/notice/`에 `YYYY-MM-DD-영문키워드.webp`(가로 1600px 또는 세로 1600px, 비율 유지). 글 안에서는 `<figure class="post-figure">`(가로 사진), `<figure class="post-figure is-portrait">`(세로 사진: 폭 460px로 제한) — 스타일은 사진이 들어간 글의 전용 `<style>` 블록에 있으므로 2026-12-10 글을 양식으로 쓸 것. `img`에는 width·height를 넣어 비율을 고정.
- **공유 미리보기(og:image)**: 사진이 있는 글은 1200×630 JPG를 따로 만들어 지정(없으면 사이트 기본 `og-image.jpg`).
