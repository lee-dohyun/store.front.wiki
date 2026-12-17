# 로컬 개발 · 배포 가이드

## 1. 스택 및 스크립트 (`package.json`)

- **스택**: Next.js `16.4.1`, React `^19.0.0`, Tailwind CSS `^4`, TypeScript `^5`, Vitest `^4.1.11`, `@posselect/ui`
- **빌드 출력**: `next.config.ts` 의 `output: "standalone"`, `transpilePackages: ["@posselect/ui"]`

```bash
npm run dev           # 로컬 개발 서버 (:3000)
npm run typecheck     # tsc --noEmit
npm run lint          # eslint .
npm run test          # vitest run
npm run build         # 프로덕션 standalone 빌드
```

푸시 시 `.githooks/pre-push` 및 Claude 훅이 `scripts/verify.sh` 를 호출해 타입체크·린트·테스트를 검증합니다.

---

## 2. 환경변수 및 배포 주의사항

- **주요 서버 환경변수**: `PRODUCT_API_URL` (기본 `http://product-api.customer.svc.cluster.local:8080`)
- **CI/CD**: `main` push 시 GitHub Actions 에서 Docker Buildx + Trivy CRITICAL 취약점 게이트를 거쳐 self-hosted runner(`k3s-home`)가 `deployment/store-front -n customer` 이미지를 교체합니다.
- **`@posselect/ui` 변경 반영**: `package.json` 이 `github:lee-dohyun/posselect-ui` 를 참조하므로, 디자인 시스템 변경 시 소비 저장소 재빌드(`npm update @posselect/ui` 또는 CI 재실행)가 필요합니다.
