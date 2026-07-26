# AWS Architecture & Development Conventions Across Rob's Projects

Survey of `/Users/rob/dev/{subterrans, wynding, wynding-site, fasterpack, pollicious}` — configs, IaC, CI, and package manifests. Written to inform the fmla-helper server-side stack.

## 1. Per-Project Summary

| | subterrans | wynding | wynding-site | fasterpack | pollicious |
|---|---|---|---|---|---|
| **What it is** | Phaser 3 browser game + Astro marketing/blog site with real backend | Tower-defense game monorepo (pnpm + Turborepo) | Static Astro site hosting the wynding game build | Vite/React PWA (Lovable-origin) for team training | Vite/React SPA (Lovable-origin) for ranked-choice voting |
| **Languages** | TypeScript everywhere (game: Phaser/Vite; site: Astro/Tailwind 4; backend: TS Lambdas) | TypeScript everywhere; Node ≥22 | TypeScript/Astro | TypeScript, React 18, Vite (SWC), Tailwind, shadcn/ui | TypeScript, React 18, Vite (SWC), Tailwind, shadcn/ui |
| **IaC** | OpenTofu (`website/infra/bootstrap` + `website/infra/main`) | none in game repo (server not yet deployed) | OpenTofu (`infra/bootstrap` + `infra/main`) | OpenTofu (`infra/main`, shared axpr state) | OpenTofu (`infra/main`, shared axpr state) |
| **Compute** | Lambda (Node 22, 5 functions, esbuild-bundled) | `apps/server` Lambda handler exists, **not yet deployed** | none (static) | none on AWS (Supabase edge functions) | none on AWS (Supabase Postgres/RPC) |
| **API layer** | API Gateway HTTP API behind CloudFront `/api/*` behavior | planned "Function URL / API Gateway" (handler comment) | — | — | — |
| **Frontend hosting** | S3 + CloudFront (OAC, private bucket) | via wynding-site | S3 + CloudFront (OAC) | S3 + CloudFront (OAC) | S3 + CloudFront (OAC) |
| **Data** | S3 (playtrace bucket, AES256, 90-day lifecycle) | — | — | Supabase Postgres | Supabase Postgres |
| **Auth** | Cognito (passwordless email OTP, Essentials tier) + SES | — | — | Supabase Auth | Supabase Auth |
| **Email** | SES (domain identity, DKIM, custom MAIL FROM, DMARC) | — | — | Resend (DNS verified via Route53; SES-backed) + Twilio SMS | — |
| **DNS/Certs** | Route53 + ACM (us-east-1 for CloudFront) | — | Route53 + ACM | Route53 + ACM | Route53 + ACM |
| **Secrets** | none needed server-side (env vars set by Terraform; IAM roles) | — | GH Actions env vars/secrets | GH env vars (VITE_* are public) | GH env vars; `SECURITY_ROTATION.md` documents rotation |
| **Deploy** | GH Actions, OIDC role, `aws s3 sync` + CF invalidation; game→site via submodule bump workflow | CI only (verify/build/a11y/determinism gates) | GH Actions OIDC; polls game repo every 15 min, pins SHA in `game-version` file | GH Actions OIDC | GH Actions OIDC |
| **Package mgr** | npm (game), pnpm (site) | pnpm 10 + Turborepo | pnpm | npm (bun.lockb legacy) | npm (bun.lockb legacy) |
| **Testing** | Vitest + Playwright e2e (chromium + webkit determinism), coverage local-only | Vitest (≥90% line+branch on core pkgs) + Playwright/axe-core a11y gate | — | Vitest configured | ESLint only |
| **Last activity** | Jul 2026 | **Jul 25, 2026 (newest)** | **Jul 26, 2026 (newest)** | May 2026 | May 2026 |

## 2. Per-Project Notes (file references)

### subterrans — the full-stack reference architecture
The only project with a deployed AWS server component. Layout: game in `code/` (repo `LightAxe/subterrans`), site + infra in `website/` (separate repo `LightAxe/subterrans-web`, game vendored as a git submodule).

- **IaC**: `/Users/rob/dev/subterrans/website/infra/bootstrap/` creates the S3 state bucket + DynamoDB lock table (local state, one-time); `/Users/rob/dev/subterrans/website/infra/main/` has everything else, split by concern: `main.tf`, `s3.tf`, `cloudfront.tf`, `acm.tf`, `dns.tf`, `api.tf`, `lambda.tf`, `cognito.tf`, `ses.tf`, `github-oidc.tf`.
- **Lambda pattern** (`infra/main/lambda.tf`): TS sources in `infra/lambdas/src/*.ts` (one file per handler: `initiate`, `verify`, `logout`, `me`, `playtrace`), shared code in `src/lib/` (`http.ts` response envelope helpers, `cognito.ts`, `cookies.ts`). `infra/lambdas/build.mjs` bundles each handler with esbuild into a self-contained ESM `.mjs` (target node22, AWS SDK v3 bundled in for fast cold starts); Terraform `null_resource` with a source-content-hash trigger reruns the build, `archive_file` zips per handler. Runtime `nodejs22.x`, 256–512 MB, 10 s timeout, explicit CloudWatch log groups with 14-day retention.
- **IAM discipline**: two handler groups, each with its own role scoped to exactly what it needs (Cognito Admin\* for auth handlers; `s3:PutObject` on one bucket for playtrace) — "do NOT collapse... broadening blast radius" (`lambda.tf` header comment).
- **API layer** (`api.tf`): API Gateway **HTTP API** (v2), `$default` auto-deploy stage, per-route throttling overrides, JSON access logs. CloudFront proxies `/api/*` to it (`cloudfront.tf:93-123`) with `Managed-CachingDisabled` + `Managed-AllViewerExceptHostHeader`, so the API is same-origin with the site — no CORS.
- **Auth**: Cognito user pool, passwordless email-OTP (`USER_AUTH` + `EMAIL_OTP`), Essentials tier, sends via SES domain identity; httpOnly cookies set by Lambdas (`COOKIE_DOMAIN` env).
- **Testing/tooling**: Vitest for lambdas (`infra/lambdas/test/playtrace.test.ts`), `npm run verify` (prettier + eslint + tsc + guards + tests) as both local ritual and CI gate (`code/.github/workflows/ci.yml`).

### wynding — the newest patterns (monorepo)
- pnpm workspaces + Turborepo: `packages/{types,engine,sim,render,replay,content}`, `apps/{web,server,mobile,desktop}` (ADR 0001, `/Users/rob/dev/wynding/docs/adr/0001-monorepo-and-stack.md`). Monorepo chosen *specifically because the Lambda re-uses the same sim package the client runs*.
- `apps/server/src/handler.ts` is an AWS Lambda score-validation handler (re-simulates replays); deliberately dependency-light, notes deployment will be "Function URL / API Gateway proxy integration" when wired. **No Terraform for it yet.**
- CI (`.github/workflows/ci.yml`): `pnpm run verify` = prettier check + turbo typecheck/lint/test, build smoke gate, bundle-size budget gate, axe-core a11y e2e, determinism-vs-SIM_VERSION gate. Least-privilege `permissions:`, concurrency groups, `persist-credentials: false`.
- ADR 0009: **pin all third-party GitHub Actions to full commit SHAs** with version comment — the newest security convention (older repos still use `@vN` tags).

### wynding-site — cleanest static-site infra
- `/Users/rob/dev/wynding-site/infra/bootstrap/main.tf` (state bucket + lock table, per-project: `wynding-tofu-state`/`wynding-tofu-lock`) and `infra/main/` (same file split as subterrans minus the backend pieces).
- Cross-repo composition without credentials: `check-game-version.yml` polls the game repo's public API every 15 min, commits the new SHA to a `game-version` file, dispatches `deploy.yml`, which checks out the game at the pinned SHA and builds it under `/play/`. (Subterrans does the inverse: game repo pushes a submodule bump via a deploy key, `code/.github/workflows/bump-website.yml`.)

### fasterpack / pollicious — the "Supabase + AWS front door" tier
- Both Lovable-scaffolded Vite/React/shadcn SPAs. Backend is **Supabase** (Postgres, RLS, auth, edge functions — fasterpack has `supabase/functions/{calendar-feed,export-data}`); AWS is used only for hosting: identical `infra/main/` Terraform (S3+CloudFront+ACM+Route53+OIDC), reusing a shared account-wide state backend (`axpr-tofu-state` bucket / `axpr-tofu-lock` table — `/Users/rob/dev/pollicious/infra/main/backend.tf`).
- fasterpack adds `dns_resend.tf` — Route53 records verifying the domain for Resend transactional email.
- pollicious extras: `SECURITY_ROTATION.md` (secret-rotation runbook after `.env` was once committed), `scripts/dev-local.sh` (pulls Supabase creds fresh from the GitHub Actions `production` environment via `gh` — nothing written to disk), and a daily `supabase-keepalive.yml` cron workflow.

## 3. Rob's House Style (the common denominators)

1. **OpenTofu, not Terraform-the-product, not CDK/SAM/Serverless.** Every project: HCL in an `infra/` directory, `required_version >= 1.8`, AWS provider `~> 5.70`, tagged `ManagedBy = "opentofu"`. Applied manually from the laptop (`tofu init/plan/apply` — see `subterrans/website/infra/main/README.md`); CI never runs Terraform.
2. **Two-stack layout**: `infra/bootstrap/` (S3 state bucket + DynamoDB lock, local state, one-time) and `infra/main/` (everything else, S3 backend). Files split by concern: `main.tf`, `variables.tf`, `outputs.tf`, `backend.tf`, `s3.tf`, `cloudfront.tf`, `acm.tf`, `dns.tf`, `github-oidc.tf` (+ `lambda.tf`/`api.tf`/`cognito.tf`/`ses.tf` when there's a backend). Big projects get their own state backend (`<project>-tofu-state`); small ones share `axpr-tofu-state` with a per-project key.
3. **Region**: `us-west-2` primary, always; a `us_east_1` provider alias exists solely for the CloudFront ACM cert. Same comment block explaining this appears verbatim in every `main.tf`.
4. **Default tags** on both providers: `Project = "<name>"`, `Component = "website"`, `ManagedBy = "opentofu"`.
5. **Frontend hosting**: private S3 bucket (block-all-public, AES256) + CloudFront with Origin Access Control, `PriceClass_100`, `http2and3`, IPv6, apex + www aliases, Route53 A/AAAA aliases, CAA record restricting issuance to Amazon, DNS-validated ACM cert. A `aws_cloudfront_response_headers_policy` sets HSTS (preload), nosniff, DENY framing, referrer-policy, a hand-written CSP, and a Permissions-Policy. SPAs map 403/404 → `/index.html`.
6. **Deploys**: GitHub Actions on push to `main`, `environment: production`, **GitHub OIDC → per-project scoped IAM role** (`aws-actions/configure-aws-credentials`, `id-token: write`) — **no long-lived AWS keys anywhere**. Trust policy matches the `environment:production` sub claim. Role policy is tightly scoped: sync one bucket + invalidate one distribution, nothing else. Non-secret config lives in repo **variables** (`vars.AWS_DEPLOY_ROLE_ARN`, `SITE_BUCKET_NAME`, `CLOUDFRONT_DISTRIBUTION_ID` — populated from `tofu output`); real secrets (deploy keys, analytics tokens) in Actions secrets.
7. **Two-pass `aws s3 sync`**: hashed assets `max-age=31536000, immutable`; HTML/XML/TXT (+ PWA service-worker files) `max-age=60, must-revalidate`; then `cloudfront create-invalidation "/*"`.
8. **TypeScript everywhere, Node 22.** Server code is TypeScript on `nodejs22.x` Lambda, esbuild-bundled one-file-per-handler. No Python anywhere.
9. **Serverless-only compute.** No ECS/Fargate/EC2/RDS in any project. Backends are either Lambda+API Gateway HTTP API (subterrans, planned wynding) or outsourced to Supabase (Lovable-era projects). DynamoDB appears only as the Tofu lock table.
10. **Least-privilege IAM as a stated design principle** — separate roles per Lambda group, per-route lambda permissions, comments explaining blast-radius reasoning.
11. **Tooling ritual**: `npm/pnpm run verify` (Prettier + ESLint flat config + `tsc --noEmit` + Vitest) mirrored exactly in CI; Playwright for e2e; CI has least-privilege `permissions:` and `concurrency:` groups; newest repos (wynding, ADR 0009) pin actions to commit SHAs. Every repo carries an `AGENTS.md`/`CLAUDE.md` operating guide, and ADRs/PLAN docs live in-repo.
12. **Repo topology**: split repos with credential-less composition (submodule pin or poll-and-pin SHA file) *except* when server and client must share code — then a pnpm+Turborepo monorepo (wynding, the most recent decision, ADR 0001).
13. **Email**: SES with full DKIM/SPF/custom-MAIL-FROM/DMARC hygiene when AWS-native (subterrans), Resend when app-driven (fasterpack); DNS records always managed in Terraform.
14. **Secrets posture**: avoid having server-side secrets at all (IAM roles + OIDC instead); Lambda config flows in as Terraform-set env vars; no Secrets Manager or SSM Parameter Store usage anywhere yet.

## 4. Recommendations for fmla-helper

**Recency check** (git log): the most recent patterns are wynding/wynding-site (Jul 2026), then subterrans (Apr–Jul 2026); fasterpack/pollicious (Jan 2025–May 2026) are the oldest and their Supabase backend was inherited from Lovable, not chosen — subterrans is the pattern rob built when he *chose* a backend. Where projects diverge, follow wynding-era conventions (pnpm, SHA-pinned actions) on top of the subterrans backend architecture.

To feel native, fmla-helper's server component should be:

1. **TypeScript on Lambda (`nodejs22.x`), behind an API Gateway HTTP API, proxied at `/api/*` through the site's CloudFront distribution.** This is the one proven server pattern (subterrans) and the declared plan for wynding. One `.ts` file per handler in `infra/lambdas/src/`, shared `lib/`, esbuild bundle via `build.mjs`, Terraform hash-triggered build, per-handler zips, explicit 14-day log groups, per-concern IAM roles.
2. **OpenTofu in `infra/bootstrap` + `infra/main`** with the standard file split; `us-west-2` + `us_east_1` alias; default tags `Project=fmla-helper, Component=website, ManagedBy=opentofu`. Reuse the shared `axpr-tofu-state`/`axpr-tofu-lock` backend with key `fmla-helper/main/terraform.tfstate` (the pattern for new small projects — pollicious/fasterpack) unless it's expected to grow, in which case give it its own `fmla-helper-tofu-state` bootstrap like subterrans/wynding.
3. **Frontend**: static build (Vite SPA or Astro) → private S3 + CloudFront OAC, security-headers policy with CSP, two-pass cache sync deploy. Package manager: **pnpm** (all 2026-era repos), Node 22, Prettier + ESLint flat config + Vitest + a `verify` script mirrored in CI.
4. **Deploy**: GitHub Actions on `main`, `environment: production`, OIDC-assumed `fmla-helper-github-deploy` role scoped to bucket-sync + invalidation (+ `lambda:UpdateFunctionCode` only if Lambda deploys move to CI — subterrans currently ships Lambda code via `tofu apply`, which is the simplest match). Repo variables for role ARN/bucket/distribution from `tofu output`. Pin actions to commit SHAs (ADR 0009).
5. **Storage**: S3 for artifacts; if structured data is needed, DynamoDB fits the serverless house style better than RDS (no relational DB exists in any project). Note divergence: fasterpack/pollicious use Supabase Postgres, but that was Lovable-inherited; nothing suggests rob would pick it for a fresh AWS-native backend, and fmla-helper likely handles sensitive leave/medical info — keeping data in the AWS account under scoped IAM (like subterrans' playtrace bucket) is the conservative, on-style choice.
6. **Auth** (if needed): Cognito passwordless email-OTP + SES, lifted nearly verbatim from `subterrans/website/infra/main/cognito.tf`/`ses.tf` — including the cookie-based session Lambdas.

### LLM API: Bedrock vs Anthropic API — current state and choice

**No project calls any LLM API today.** A full grep for `anthropic|openai|bedrock|claude-*|gpt|gemini` across all five repos found zero client code, zero SDK dependencies, and zero IaC references. (The only hits: a comment using the word "bedrock" figuratively in `wynding/packages/engine/src/engine.test.ts:2`, and a stale "OpenAI API" line in `pollicious/AGENTS.md`'s tech-stack list with no corresponding code, dependency, or edge function — Lovable-era doc cruft.) So fmla-helper sets this precedent fresh; there is no existing pattern to follow, only the house style to extrapolate from.

Given that house style — **no long-lived credentials anywhere** (OIDC for deploys, scoped IAM roles per Lambda, no Secrets Manager/SSM usage) — the deciding question is how the Lambda authenticates:

- **Anthropic API directly** (`@anthropic-ai/sdk`, TypeScript — matches the all-TS stack): full, same-day feature surface (streaming, prompt caching, batches, Files, structured outputs). Cost: it introduces the first long-lived secret in rob's AWS estate (an `ANTHROPIC_API_KEY`). If chosen, store it as an SSM Parameter Store SecureString read at cold start by a Lambda role scoped to that one parameter — a small, on-style addition — rather than a Terraform-managed env var (which would land the key in tfstate).
- **Amazon Bedrock**: IAM-native (the Lambda role just gets a scoped `bedrock` invoke permission — zero secrets, perfectly on-style), and the current SDKs expose the same Messages surface via the Bedrock Mantle client (`@anthropic-ai/bedrock-sdk`, model IDs prefixed `anthropic.`, e.g. `anthropic.claude-opus-5`). Cost: partner-operated with a feature subset and lag (per current platform-availability docs: no web search/fetch, no code execution, no Files/Batches/Models API, no server-side fallbacks), separate pricing, and per-region model enablement to manage.
- **Claude Platform on AWS** (Anthropic-operated, SigV4/IAM auth, AWS Marketplace billing, bare model IDs, same-day API parity via `@anthropic-ai/aws-sdk`): structurally the best of both — IAM auth like Bedrock, full API surface like first-party. Requires an Anthropic workspace ID + region config.

**Recommendation:** prefer an IAM-authenticated path, because "no stored secrets" is the strongest and most deliberate convention in this codebase. First choice: **Claude Platform on AWS** (IAM auth + full parity). If that's not available to rob's account/workspace, choose based on feature needs: **Bedrock** if fmla-helper only needs core Messages/streaming/tool-use/caching (likely sufficient for form-help/summarization workloads), or **direct Anthropic API + SSM SecureString** if it needs the fuller platform surface. All three use official Anthropic SDKs in TypeScript, called from the same Lambda-behind-CloudFront `/api/*` shape as subterrans — with streaming responses passed through (API Gateway HTTP API buffers; use Lambda response streaming via a Function URL origin behind CloudFront if token-streaming UX matters, which is also the deployment shape the wynding server handler anticipates).

## 5. Key File Index

- Full-stack reference: `/Users/rob/dev/subterrans/website/infra/main/` (`api.tf`, `lambda.tf`, `cognito.tf`, `ses.tf`, `cloudfront.tf`, `github-oidc.tf`), `/Users/rob/dev/subterrans/website/infra/lambdas/` (`build.mjs`, `src/`, `src/lib/http.ts`)
- Static-site reference (cleanest/newest): `/Users/rob/dev/wynding-site/infra/{bootstrap,main}/`, `/Users/rob/dev/wynding-site/.github/workflows/deploy.yml`
- Shared-state-backend variant: `/Users/rob/dev/pollicious/infra/main/backend.tf`, `github-oidc.tf`, `cloudfront.tf` (SPA error mapping + CSP)
- Monorepo + server-shares-sim rationale: `/Users/rob/dev/wynding/docs/adr/0001-monorepo-and-stack.md`; Lambda handler shape: `/Users/rob/dev/wynding/apps/server/src/handler.ts`
- CI conventions: `/Users/rob/dev/wynding/.github/workflows/ci.yml`, `/Users/rob/dev/wynding/docs/adr/0009-pin-github-actions-to-commit-shas.md`
- Ops runbooks: `/Users/rob/dev/subterrans/website/infra/{bootstrap,main}/README.md`, `/Users/rob/dev/pollicious/SECURITY_ROTATION.md`, `/Users/rob/dev/pollicious/scripts/dev-local.sh`
