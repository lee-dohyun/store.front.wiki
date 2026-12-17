# store.front 위키

`store.front`는 PosSelect 쇼핑몰의 **메인 랜딩 및 안내 페이지**를 담당하는 Next.js(`16.4.1`) App Router 서비스입니다(`www.posselect.com`, `home.posselect.com`).

## 핵심 역할

- **메인 큐레이션**: 프로모션 배너 캐러셀, 퀵메뉴, 베스트/신상품/카테고리별 추천 상품, 찜 하트 연동
- **공지 · 안내 · 약관 페이지**: 공지사항(`/notices`), FAQ(`/faq`), 배송(`/shipping`), 안전거래(`/safe-trade`), 청소년보호정책(`/youth-policy`), 회사소개(`/about`), 채용(`/careers`), 입점/광고 문의(`/partners`, `/ads`), 약관/개인정보(`/terms`, `/privacy`), 프로필(`/profile`)
- **공통 UI 적용**: `@posselect/ui` (npm git dependency)와 런타임 웹 컴포넌트 셸(`https://shell.posselect.com/v1/header.js`, `footer.js`) 조합

## 페이지

- [아키텍처 · 라우팅](Architecture-and-Routing) — App Router 라우트, BFF `/api/store/main/*`, `force-dynamic`·NetworkPolicy 제약, SEO(`sitemap.xml`/`robots.txt`), 에러 바운더리
- [주요 기능 · 백엔드 연동](Features-and-Integration) — 메인 모듈 데이터 페칭, 찜·인증 연동, 사용자 설명서 링크
- [로컬 개발 · 배포 가이드](Local-Development-and-Deployment) — Vitest/TypeScript/ESLint, `verify.sh`, `@posselect/ui` 전파 및 CI/CD

## 관련 링크

- 도메인 표준 용어: [gateway Glossary](https://github.com/lee-dohyun/gateway/wiki/Glossary)
- 메인 페이지 사용자 설명서: [browse-main-page.md](https://github.com/lee-dohyun/store.front/blob/main/docs/user-guide/browse-main-page.md)
