# 주요 기능 · 백엔드 연동

## 1. 메인 큐레이션 및 데이터 연동

| 화면 영역 | 컴포넌트 / 모듈 | 연동 대상 |
|---|---|---|
| 프로모션 배너 | `components/BannerCarousel.tsx` | `product.api` (`/api/products/main/banners`) |
| 퀵 메뉴 | `components/HomeQuickMenu.tsx` | 주요 카테고리·이벤트 진입 링크 |
| 카테고리 타일 · 추천 상품 | `lib/main-categories.ts`, `lib/product-api.ts` | `product.api` (`/api/products/main/best`, `/new`, `/by-category`) |
| 상품 카드 찜 하트 | `components/Wishlist.tsx` | 게이트웨이 `product-api-wishlist-home` -> `product.api` (`/api/wishlists/**`, 선택 인증) |
| 로그인 상태 확인 | `posselect-shell` 헤더 | 게이트웨이 `auth-api-home` -> `auth.api` (`/api/auth/me`) |

- **이미지 도메인 허용 (`next.config.ts`)**: `https://posselect.com`, `https://image.posselect.com`
- **SEO**: `app/sitemap.ts` 는 `www.posselect.com` 의 공개 페이지와 공지사항을 생성하며, `public/robots.txt` 에 `www.posselect.com/sitemap.xml` 과 `product.posselect.com/sitemap.xml` 을 함께 명시합니다(`/profile`, `/api`, `/health` 제외).

## 2. 사용자 설명서

- [메인 페이지 이용 안내 (browse-main-page.md)](https://github.com/lee-dohyun/store.front/blob/main/docs/user-guide/browse-main-page.md)
