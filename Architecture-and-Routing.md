# 아키텍처 · 라우팅

## 1. 호스트 및 진입 구조

- **대표 호스트**: `www.posselect.com` (`home.posselect.com` 의 GET/HEAD 페이지 요청은 게이트웨이 `store-front-home-canonical` 이 경로·쿼리를 유지한 채 `301` 리다이렉트)
- **공통 크롬**: `app/layout.tsx` 에서 `<posselect-header>` 와 `<posselect-footer>` 를 `shell.posselect.com/v1/*.js` (`strategy="beforeInteractive"`)로 로드하며, JSON-LD(`components/JsonLd.tsx`)와 `lib/site.ts` 의 `rootMetadata` 를 포함합니다.

---

## 2. 라우트 구성 (`app/`)

| 경로 | 구분 | 설명 |
|---|---|---|
| `/` | SSR (`force-dynamic`) | 메인 큐레이션 페이지 (`app/page.tsx`) |
| `/notices`, `/notices/[id]` | 페이지 | 공지사항 목록 및 상세 |
| `/faq` | 페이지 | 자주 묻는 질문 |
| `/shipping`, `/safe-trade`, `/youth-policy` | 페이지 | 배송·안전거래·청소년보호정책 안내 |
| `/about`, `/careers`, `/partners`, `/ads` | 페이지 | 회사소개·채용·입점/광고 안내 |
| `/terms`, `/privacy`, `/profile` | 페이지 | 이용약관·개인정보처리방침·프로필 |
| `/api/store/main/banners`, `/best`, `/new`, `/by-category` | Route Handler (GET) | `lib/product-api.ts` 경유 메인 큐레이션 BFF (`revalidate: 300`) |
| `/health` | Route Handler (GET) | K8s 헬스체크 |
| `/sitemap.xml`, `/robots.txt` | SEO | 공개 페이지 사이트맵 (`www.posselect.com` 12개 경로 + 공지 상세) 및 `www`/`product` 사이트맵 선언 |

- **에러 바운더리**: `app/error.tsx`, `app/global-error.tsx`, `app/not-found.tsx`

---

## 3. 인프라 · 게이트웨이 의존 제약

1. **`app/page.tsx` 의 `export const dynamic = "force-dynamic"` 유지 필수**: 서버 컴포넌트가 `PRODUCT_API_URL` (`http://product-api.customer.svc.cluster.local:8080`)을 직접 호출하므로, `force-dynamic` 이 빠지면 GitHub 러너 Docker 빌드 시 프리렌더링 실패로 배포가 멈춥니다.
2. **예외 삼키기 금지**: `getBestProducts()` 등에서 인프라 장애 시 빈 배열을 반환하지 않고 예외를 던져 `app/error.tsx` 가 500 장애 안내를 렌더링하도록 유지합니다.
3. **K8s NetworkPolicy (`allow-product-api`)**: `app: store-front` 라벨이 `product-api` ingress 허용 목록에 반드시 포함되어야 합니다.
4. **쓰기 메서드 차단 (`store-front-block-write`)**: 게이트웨이가 `www`/`home` 호스트의 비-API `POST/PUT/PATCH/DELETE` 를 `403` 으로 차단하므로, Server Action이나 쓰기 Route Handler 를 이 앱에 추가하지 않습니다.
