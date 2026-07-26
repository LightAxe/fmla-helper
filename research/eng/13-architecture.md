# 13 — System Architecture

**Status:** Synthesis complete, 2026-07-26.
**Inputs:** [`10-aws-conventions.md`](10-aws-conventions.md) (house style), [`11-claude-integration.md`](11-claude-integration.md) (model/provider/agent design), [`12-pdf-generation.md`](12-pdf-generation.md) (form fill), plus the FMLA domain docs for product context. Domain docs 01 (overview), 05 (condition scenarios), and 07 (verification report) landed after this synthesis was drafted and are now on disk — the M5/M8 dependencies on them are satisfied.
**Decided constraints (given):** ephemeral privacy posture (no health information persisted server-side), public AGPL-3.0 repo, v1 = WH-380-E and WH-380-F only, model = Claude Haiku 4.5, rob hosts on AWS.

Where this doc deviates from a source doc, the deviation is called out inline with a **Deviation:** marker. There are three: the chat route uses a Lambda Function URL instead of API Gateway (pre-authorized by doc 10 §4 itself), compute stays in us-west-2 rather than doc 11 §1.9's "deploy in us-east-1" (§3 below), and log retention is 14 days rather than doc 11 §4.5's 30 (house standard, and shorter is better for this product).

---

## 1. System overview

fmla-helper is a static React SPA served from S3 through CloudFront, backed by exactly two TypeScript Lambdas and zero databases. The browser holds the entire session — conversation history and a typed `FormState` — and re-sends it on every request; the server is fully stateless, so "delete my data" is closing the tab. The **chat Lambda** (behind a response-streaming Function URL at `/api/chat`) runs one interview turn against Claude Haiku 4.5 on Bedrock's Mantle endpoint (`data_retention_mode: none`), streaming tokens back as SSE and validating/merging `update_form_state` tool patches. The **pdf Lambda** (behind the house API Gateway HTTP API at `/api/*`) runs the final structured-output extraction, validates it, fills the pinned DOL AcroForm with pdf-lib via a per-revision field-map JSON, appends an optional Provider Briefing Sheet page, and returns the PDF bytes base64-encoded in the response — never touching a bucket. Health information exists in exactly three places, all transient: the user's browser, Lambda invocation memory, and Bedrock's TTL-bounded prompt cache.

```mermaid
flowchart LR
  subgraph client [User's browser — the only durable store, and it's theirs]
    SPA["React SPA (Vite, TS)\nholds: message history + FormState\n+ session UUID (in memory / sessionStorage)"]
  end

  subgraph edge [Edge]
    WAF["AWS WAF (CLOUDFRONT scope, us-east-1)\nrate rule + managed rules"]
    CF["CloudFront\nOAC to all origins, TLS, CSP headers\ncaching disabled on /api/*"]
  end

  subgraph usw2 [us-west-2 — house region, all compute & infra]
    S3["S3 private bucket\nstatic SPA assets only\n(never any user data)"]
    FURL["chat Lambda\nFunction URL, RESPONSE_STREAM\nSSE token streaming, tool loop"]
    APIGW["API Gateway HTTP API\n/api/* (throttled, content-free access logs)"]
    PDFL["pdf Lambda\nextraction → validate → pdf-lib fill\n→ base64 PDF in response"]
  end

  subgraph use1 [us-east-1 — inference only, nothing at rest]
    BR["Bedrock Mantle\nanthropic.claude-haiku-4-5\ndata_retention_mode: none\ninvocation logging: off"]
  end

  SPA -->|HTTPS| WAF --> CF
  CF -->|"default (*)"| S3
  CF -->|"/api/chat (streams through)"| FURL
  CF -->|"/api/pdf, /api/health"| APIGW --> PDFL
  FURL -->|"SigV4 (IAM role, no secrets)"| BR
  PDFL -->|"SigV4 — one extraction call"| BR

  style client fill:none
  style use1 stroke-dasharray: 5 5
```

**No DynamoDB, no RDS, no S3 objects with user content, no queues, no sessions, no cookies.** The only stateful AWS resources in the whole stack are the Terraform lock table and the static-asset bucket.

---

## 2. Component design

### 2.1 Frontend SPA

**Stack:** Vite + React + TypeScript + Tailwind, pnpm, Node 22 — the house SPA pattern (doc 10: fasterpack/pollicious are Vite/React SPAs; doc 10 §4.3 recommends "Vite SPA or Astro" and this is an app, not a content site). Prettier + ESLint flat config + Vitest + Playwright, `pnpm run verify` mirrored in CI (doc 10 §3.11).

**Client-held state is the ephemerality mechanism.** The Messages API is stateless, so the client keeps and re-sends everything (doc 11 §2.3):

```ts
interface Session {
  sessionId: string;              // random UUID, used only for content-free telemetry correlation
  form: "wh380e" | "wh380f" | null; // chosen in turn 1 of the interview
  history: MessageParam[];        // full Anthropic-shape conversation incl. tool_use/tool_result blocks
  formState: FormState;           // server-merged after each turn, returned in the SSE terminal event
}
```

- **Storage:** in-memory, mirrored to `sessionStorage` (tab-scoped, user's own device, gone on tab close) so an accidental refresh doesn't destroy a 30-turn interview. A visible **"Delete everything"** button clears both. This is client-side persistence on the user's machine, which the ephemerality promise permits; flagged as a confirmable default in §8.
- **UI surfaces:** chat pane with token streaming; a live progress checklist rendered from `FormState` ("9 of 16 sections answered" — the reason incremental tool-based state was chosen, doc 11 §2.3.1); the summarize-and-confirm review screen showing the *server-rendered* FormState with per-field `source_quote`s; persistent not-legal-/not-medical-advice disclaimer (doc 11 §4.1); the keyword-triggered 988 crisis banner that pins independently of model behavior (doc 11 §4.3.5); deadline callouts ("you have 15 calendar days", computed return-by date — doc 04 §12.1); PDF download with the briefing-sheet toggle.
- **Streaming client:** `fetch()` + `ReadableStream` SSE parsing (not `EventSource` — we need POST bodies). On the `/api/chat` route the client also computes `x-amz-content-sha256` over the request body via WebCrypto — required by CloudFront OAC on POSTs to a Lambda Function URL origin (see §2.2).
- **What the client never does:** call Bedrock, hold AWS credentials, or talk to any third-party origin. `connect-src 'self'` in the CSP is load-bearing.

### 2.2 API layer: hybrid — Function URL for chat, API Gateway for the rest

The house pattern is API Gateway HTTP API proxied at `/api/*` behind CloudFront (doc 10 §2, subterrans `api.tf`/`cloudfront.tf`). The problem: **API Gateway buffers Lambda responses end-to-end — it does not support Lambda response streaming on any API type** — so token-by-token streaming, the core chat UX, is impossible through it. Doc 10 §4 anticipated exactly this: *"API Gateway HTTP API buffers; use Lambda response streaming via a Function URL origin behind CloudFront if token-streaming UX matters, which is also the deployment shape the wynding server handler anticipates."*

**Recommendation: split by route.**

| Route | Front door | Why |
|---|---|---|
| `POST /api/chat` | **Lambda Function URL**, `InvokeMode: RESPONSE_STREAM`, behind a dedicated CloudFront behavior | Only Lambda invocation path that streams; Node-only among managed runtimes (doc 11 §7), which we are |
| `POST /api/pdf`, `GET /api/health` | **API Gateway HTTP API** behind the house `/api/*` behavior | House pattern intact: per-route throttling, `$default` auto-deploy stage, content-free JSON access logs; responses are buffered anyway (a PDF is not streamed) |

**Deviation** from doc 10's pure `/api/*`-through-API-GW pattern, for the chat route only, on doc 10's own advice. The alternative of putting *everything* on Function URLs was rejected (loses API GW's throttling and access logs on the buffered routes for no benefit); the alternative of no streaming was rejected (a 3–5 s dead wait per turn, 30 turns per session, is a materially worse product).

**How streaming passes through CloudFront** (all verified against current AWS behavior; wire this exactly):

- CloudFront **does not buffer** streamed origin responses — chunked/streamed bytes are forwarded to the viewer as they arrive. The chat behavior uses `Managed-CachingDisabled` + `Managed-AllViewerExceptHostHeader` (same policies as the house `/api/*` behavior, doc 10 §2 subterrans `cloudfront.tf:93-123`).
- The Lambda handler is wrapped in `awslambda.streamifyResponse()`, sets `Content-Type: text/event-stream`, `Cache-Control: no-store`, and writes SSE frames as they come off the Bedrock stream.
- **Timeouts:** CloudFront's origin response timeout (default 30 s) is time-to-first-byte *and* inter-byte idle, not total duration — a live SSE stream resets it continuously. The handler emits an SSE comment (`: ping`) every 10 s during silent phases (tool-loop model calls) so idle never approaches 30 s. Chat Lambda timeout: **120 s** (a turn with a 3-iteration tool loop worst-cases around 30–45 s; 120 gives margin). Function URL max duration equals the Lambda timeout, well under the 15-minute streaming ceiling.
- **Streaming limits:** soft cap 20 MB per streamed response; bandwidth unthrottled for the first 6 MB then ~2 MB/s. An SSE chat turn is a few KB — irrelevant.
- **Origin lockdown:** the Function URL uses `AuthType: AWS_IAM` plus a CloudFront **Origin Access Control for Lambda Function URLs**, with a `lambda:InvokeFunctionUrl` resource policy scoped to the distribution ARN. The URL is then uninvocable except via CloudFront — so WAF and the CSP'd same-origin path cannot be bypassed. Known OAC caveat: CloudFront signs origin requests but not bodies, so **POST/PUT viewers must send `x-amz-content-sha256`** (hex SHA-256 of the body) or the origin returns 403. The SPA computes it with `crypto.subtle.digest` (§2.1); it's four lines of client code.
- API Gateway keeps the house shape: HTTP API, `$default` stage, per-route throttling overrides, JSON access logs with no bodies (HTTP API access logs cannot contain payloads, which suits us).

Because both routes sit behind the site's own CloudFront distribution, **the API is same-origin — no CORS anywhere** (house rationale, doc 10 §2).

### 2.3 Chat handler Lambda

One file, `infra/lambdas/src/chat.ts`, esbuild-bundled per house Lambda pattern (doc 10 §2 subterrans `lambda.tf`), importing the shared workspace packages (§5.1). Implements doc 11 §7's `runTurn` essentially verbatim; this section adds the transport and the cache analysis.

**Request** (client → server, full session each time):

```jsonc
POST /api/chat
{
  "form": "wh380e",                    // or "wh380f" | null before selection
  "history": [ /* MessageParam[] — full conversation incl. prior tool_use/tool_result blocks */ ],
  "formState": { /* client-held FormState from the previous response */ },
  "clientContext": { "today": "2026-07-26" }   // date lives in the FIRST USER MESSAGE / request, never the system prompt (cache rule, doc 11 §2.1)
}
```

**Server-side guardrails, enforced before any model call:** history ≤ 100 messages (~60 user turns), per-message user text ≤ 2,000 chars, request body ≤ 300 KB, tool-loop ≤ 3 iterations per turn, `max_tokens: 1024`. Exceeding the turn cap returns a polite SSE `error` event telling the user to review and generate. These caps are the per-session cost ceiling (§4.4).

**Response** (SSE):

```
event: token   data: {"text":"..."}          // repeated; text deltas from every model call in the tool loop
event: state   data: {"formState":{...}}     // after each validated update_form_state merge (drives the checklist live)
event: turn    data: {"appendToHistory":[...assistant + tool_result messages...],
                      "formState":{...}, "done":false,
                      "usage":{"in":..,"cacheRead":..,"cacheWrite":..,"out":..}}   // terminal event
event: error   data: {"type":"rate_limited" | "turn_cap" | "upstream" | ...}       // types only, never content
```

The tool loop (`stop_reason === "tool_use"` → validate patch → append `tool_result` → call again) runs **inside one Lambda invocation**, streaming text from every iteration, so the client never round-trips mid-turn. The terminal event hands back everything the client must append to `history`, keeping client and server views byte-identical — which matters for the cache (next).

**Bedrock call:** `AnthropicBedrockMantle` from `@anthropic-ai/bedrock-sdk`, model `anthropic.claude-haiku-4-5`, endpoint `bedrock-mantle.us-east-1.api.aws`, SigV4 via the execution role — no secrets (doc 11 §1.9, §7). The provider abstraction stays confined to `src/llm/client.ts` exactly as doc 11 §1.9 prescribes.

**Prompt-cache analysis — what actually hits.** The prompt renders `tools → system → messages` with two breakpoints (doc 11 §2.1): a 1-hour-TTL breakpoint after the last system block (~20 K tokens of tools + guardrails + FMLA knowledge base + field reference + interview policy, byte-frozen) and a rolling 5-minute breakpoint on the latest user turn. Given Bedrock's cache semantics (account-scoped, exact-prefix-match, TTL refreshed on every hit; verified on the live model card 2026-07-26: min 4,096 tokens per checkpoint, max 4 checkpoints, 5 m/1 h TTLs, checkpoints allowed in system/messages/tools):

- **The 20 K system prefix is shared across all sessions and all users** — it is identical bytes for everyone, so it is one cache entry for the whole product. With ≥1 request per hour anywhere on the site, the refresh-on-hit semantics keep it permanently warm: the 2× write is paid roughly once per deploy (any prompt edit changes the bytes and cold-starts it globally — expected, fine) and essentially never again. This is the entry doing ~85 % of the cost work.
- **The conversation prefix is per-session by construction** — histories diverge from the first user byte, so cross-session hits are impossible and not expected. Within a session, turn N reads the entry turn N−1 wrote; the 5 m TTL (refreshed per hit) survives normal reply cadence. A >5-minute thinking pause expires only the *conversation* entry: the next request still hits the 1 h system entry and merely re-writes the conversation tokens at 1.25× — a fraction of a cent. This is why the two-tier TTL split exists (doc 11 §2.1).
- **The 4,096-token Haiku minimum is cumulative prefix length at the checkpoint, not increment size.** Both checkpoints sit beyond the ~20 K system prefix, so both clear the minimum from turn 1 — including the rolling one when the conversation is still tiny. The real trap is a future "slim down the prompt" refactor dropping the prefix below 4,096: caching silently stops (`cache_creation_input_tokens: 0`, no error). Mitigation: a CI guard asserting the rendered prefix ≥ 6,000 tokens, plus the production cache-hit-ratio metric (doc 11 §6.6).
- The cache lives Bedrock-side, so **concurrent Lambda containers share it** — no per-container warmup concern. Byte-stability rules from doc 11 §2.1 are law: no timestamps/session IDs in system text, never vary the tool list, today's date rides in the first user message.
- The extraction call (§2.4) sends the identical system bytes → it, too, is a cache read.

Optional cache pre-warm at page load (`max_tokens: 0` against the exact prefix, doc 11 §5.3) is deferred until measured turn-1 TTFT says otherwise.

**Guardrails in the prompt** are doc 11 §4 wholesale: not-legal/not-medical framing, enumerated refusal classes with redirects (DOL WHD 1-866-487-9243), the crisis protocol that overrides interview flow (988 resources; the app-layer keyword banner as the floor), fabrication refusal. All of it lives in the cached prefix and is red-team-gated (doc 11 §6.4).

### 2.4 Extraction + PDF Lambda

`infra/lambdas/src/pdf.ts`, behind API Gateway. Triggered when the client, after the confirm screen, posts:

```jsonc
POST /api/pdf
{ "form": "wh380e", "history": [...], "formState": {...},
  "options": { "includeBriefingSheet": true } }
```

Pipeline, per doc 11 §3 and doc 12:

1. **Extraction:** one structured-outputs call (`output_config` json_schema; same Zod source of truth as the tool schema) over the transcript + confirmed FormState. Every field is a tagged status object — `provided | unknown | needs_provider | not_applicable` — so absence is an active decision, never an invention (doc 11 §3.2).
2. **Validation:** Zod parse, then the business rules the schema can't express — status⇔value coherence, date sanity, cross-field rules (intermittent ⇒ frequency/duration, F-form ⇒ relationship), per-field AcroForm length caps from the field map, and the no-contradiction check against the user-confirmed FormState. One retry with the rule IDs appended; on second failure, fall back to the confirmed FormState (per-patch-validated, user-confirmed — a safe floor) with "double-check the marked fields" flags in the response (doc 11 §3.3). Never emit a PDF from unvalidated JSON.
3. **Sanitization (the PDF is the prompt-injection sink):** strip control characters and non-printing Unicode, normalize newlines, pre-normalize to WinAnsi/Latin-1 (pdf-lib throws on unencodable characters — emoji get transliterated or rejected at the interview layer, doc 12 §8), enforce length caps. Values are escaped strings only, never markup; the filler writes **only** field IDs present in the per-revision field map — a hallucinated field name cannot reach the document (doc 11 §4.4).
4. **Fill:** `@cantoo/pdf-lib` (MIT, maintained fork; doc 12 §2) against the hash-pinned template shipped inside the Lambda bundle (~480 KB for both forms, loaded once per container). Driven entirely by `forms/<form>/<revision>/fieldmap.json` — semantic keys → exact ugly field names, kind, on-values, `multiline`/`fontSize` hints (doc 12 §5.2). Handles the known quirks: byte-exact names with curly apostrophes, multi-widget group select via the `/V`+`/AS` helper, `enableMultiline()+setFontSize(9)` on the ~8 narrative fields, the shared `Employee Name` header, continuation-line flow, and the **WH-380-F shared-field-name bug** — fill the more consequential group via the field, draw an "X" overlay at the second box's widget rect when both questions apply (rects live in the field map; doc 12 §1.2#2). Provider/signature fields are never touched; employee-section fields get `enableReadOnly()`; **never `form.flatten()`** (doc 12 §6).
5. **Briefing sheet** (§2.5), if toggled on.
6. **Return the bytes directly — no S3, ever.** API Gateway proxy response: `statusCode: 200`, `isBase64Encoded: true`, body = base64 PDF, `Content-Type: application/pdf`, `Content-Disposition: attachment; filename="WH-380-E-draft.pdf"`, `Cache-Control: private, no-store` (doc 12 §7).

**Size limits, checked:** filled outputs measured at ~238 KB (E) / ~297 KB (F + briefing page) → ~320–400 KB base64. Headroom for the hypothetical 1–2 MB PDF: base64 of 2 MB is ~2.7 MB, under the **6 MB Lambda synchronous response cap**, API Gateway's **10 MB payload cap**, and CloudFront's pass-through (no practical response ceiling with caching disabled). Base64-via-API-GW is the right encoding — `isBase64Encoded` is the standard binary path and nothing here approaches the limits; a streaming Function URL for the PDF would buy nothing. The doc-12 fallback (S3 + presigned + immediate delete) stays on the shelf, adopted only under demonstrated need, because it puts PHI at rest however briefly (doc 12 §7).

**Timeout budget:** Lambda timeout 25 s inside API Gateway HTTP API's 30 s integration ceiling. Extraction typically runs 5–12 s; the single validation retry fires only if ≥10 s remain, otherwise the handler goes straight to the FormState fallback. Memory 512 MB (house range; pdf-lib fill is <200 ms).

**Maximal-privacy variant, noted not chosen:** pdf-lib runs in browsers, so the fill module could move client-side — the server would return only validated field-value JSON and the finished document would never transit the server (doc 12 §2, §7). Deferred for v1 (one render path to QA, templates out of the client bundle); the field-map-driven module is written to be isomorphic so this remains a later swap, not a rewrite.

### 2.5 Provider Briefing Sheet

Per doc 12 §3: an appended US-Letter page 5 (`doc.addPage()` + `drawText`, proven in the PoC), visually distinct from the government form, containing the patient's self-reported summary — who the patient is, condition in their own words, treatment dates they recall, requested leave pattern, which Part A categories the reported facts *appear* to match — plus the `needs_provider` field list ("your provider must complete items …", doc 11 §3.2) and the mandatory disclaimer: *"This page is not part of DOL Form WH-380-E/F. Prepared from the patient's self-report. The certification must reflect the provider's own medical judgment. Detach or disregard freely."* Content additions from the domain docs: the diagnosis-is-optional note (doc 04 §12.8), GINA scope reminders (doc 04 §12.9), and the classic-insufficiency warnings ("as needed"/"varies" will bounce — doc 06 §2.1–2.2). Appended-page default ON with a user toggle to omit (flip to separate-file if employer scanners ever complain — one line). Known gap: the drawn page is untagged (accessibility); acceptable for v1 since the same content appears in the chat, revisit later (doc 12 §8).

---

## 3. The region question, resolved

House rule: everything in `us-west-2`, with a `us_east_1` provider alias solely for the CloudFront ACM cert (doc 10 §3.3). Doc 11 §1.3/§1.9 found Haiku 4.5 in-Region on Bedrock only in us-east-1 (US), and recommended "deploy in us-east-1."

**Verified against the live AWS model card today (2026-07-26):** us-west-2 offers Haiku 4.5 only via Geo (`us.anthropic.claude-haiku-4-5-20251001-v1:0`, processing may land in us-east-1/us-east-2/us-west-2) or Global profiles on the classic `bedrock-runtime` endpoint; **in-Region: no**. The Mantle endpoint (`anthropic.claude-haiku-4-5`, the Messages-API-native path doc 11 chose) lists Geo/Global as **N/A** — Mantle is strictly in-region, and its US home is us-east-1. Doc 11's findings stand unchanged.

Options considered:

| | Stack region | Bedrock path | Verdict |
|---|---|---|---|
| A | **us-west-2 (house)** | Mantle in **us-east-1**, called cross-region by the Lambdas | **Chosen** |
| B | us-east-1 (whole stack) | Mantle in-region, co-located | Rejected — breaks the strongest-stated house convention for ~70 ms |
| C | us-west-2 | Geo profile `us.anthropic…` on bedrock-runtime | Rejected — abandons the Mantle client doc 11 validated (strict tools, structured outputs, cache semantics), non-deterministic processing region, ~10 % geo premium (doc 11 §1.4, unverified) |

**Recommendation: Option A.** All infrastructure — S3, CloudFront config, both Lambdas, API Gateway, IAM, logs — lives in us-west-2 per house convention; the Mantle client is constructed with `awsRegion: "us-east-1"`, a value that already exists as an explicit parameter in the one provider-boundary module (doc 11 §7 `src/llm/client.ts`). Reasoning:

- **Ephemerality makes stack region privacy-neutral.** Nothing rests anywhere, so the only privacy-relevant locus is *where inference processes* — and Mantle-in-us-east-1 is the strictest available posture (single-region processing, `data_retention_mode: none`). Moving the Lambdas to us-east-1 would improve nothing a user could ever observe.
- **The cost is ~60–80 ms of cross-region RTT per Bedrock call** (2–3 calls in a tool-loop turn ⇒ ≲250 ms worst case), buried under 1.5–4 s of model generation and invisible inside a token stream. Inter-region data transfer at our payload sizes is cents/month.
- **The convention is worth more than the milliseconds.** One region for all of rob's operational muscle memory, verbatim `main.tf` comment blocks, the shared `axpr-tofu-state` backend, and future stacks. The `us_east_1` alias the house already carries gains one more legitimate tenant anyway: the WAF Web ACL, which must be created in us-east-1 for `CLOUDFRONT` scope (§5.2).
- **Reversible in one line.** If Bedrock ever lights up in-Region Haiku (or its successor) in us-west-2, the fix is editing one string in `client.ts`. Option B would be a stack migration.

**Deviation** from doc 11 §1.9's "deploy in us-east-1", which conflated "the Bedrock endpoint region" with "the deploy region" — its own §2.3 ephemerality argument is precisely why they need not be the same. Operational note: Bedrock Service Quotas and the retention-mode setting are checked/configured against **us-east-1** (doc 11 §1.5's pre-launch quota check), and CloudWatch Bedrock metrics/alarms (§4.4) live in us-east-1 too.

---

## 4. Ephemerality & security design / threat model

### 4.1 No-PHI-at-rest audit, component by component

| Component | User content at rest? | Enforcement |
|---|---|---|
| Browser | Yes — deliberately; it's the user's device (memory + tab-scoped sessionStorage, "Delete everything" button) | User-controlled |
| CloudFront | No. **Standard access logs: OFF** (v1 decision — even though logs carry only URL+IP metadata, all API calls are POSTs with content in bodies that logs can't capture; we still decline the IP/timestamp trail). No Lambda@Edge, no CloudFront Functions touching bodies | Terraform: no logging config block |
| WAF | No bodies persisted. **Full WAF logging: OFF.** Sampled requests (rule-match debugging) kept ON: headers only, ~3 h non-configurable console retention, no bodies | Terraform |
| API Gateway | Access logs ON but structurally content-free (HTTP API access logs cannot include payloads): route, status, latency, requestId, sourceIp. 14-day retention | Log format string in Terraform |
| Lambda (both) | Invocation memory + `/tmp` only, gone at container recycle; nothing written to `/tmp` by design. **Allow-list logger** (doc 11 §4.5): event types, rule IDs, token counts, latency, stop_reason — never message content, tool arguments, source_quotes, FormState, PDF bytes, or validation *values*. Error handlers wrap SDK errors, re-throw type + request-id only. 14-day log retention (**Deviation** from doc 11 §4.5's 30 days: house standard is 14, and shorter serves this product) | Code review + a lint rule banning `console.log` outside the logger module; log groups explicit in Terraform |
| Bedrock | **`data_retention_mode: none`** at the account level ("Messages requests are never retained"); **model invocation logging left OFF** (its default); Anthropic structurally cannot access content on Bedrock (doc 11 §1.6). Prompt cache is TTL-bounded in-memory KV, documented as non-content-storage | Account setting; SCP condition-key enforcement (`bedrock:DataRetentionMode`) **if** rob runs an AWS Organization — open question §8 |
| S3 | Static site assets only. No playtrace-style bucket exists in this stack — deliberate divergence from subterrans, which had one, because this product must not | No bucket to misuse |
| DynamoDB | Only the shared Tofu lock table (state locks, no app data) | — |
| CloudTrail | Management events only; records that `InvokeModel` happened, never payloads | Default |
| CI/evals | Fixtures are synthetic personas only; recorded fixtures are hash-checked against the prompt (doc 11 §6.2); live eval transcripts stay local artifacts, never committed with realistic PII | Convention + review |

Residual truth to state honestly in the site's privacy page: content transits (TLS-encrypted) through CloudFront, the Lambda, and Bedrock in-flight; Bedrock's abuse-detection layer applies (doc 11 §1.6); and trust-and-safety flagging exceptions exist at every LLM provider. "Ephemeral" means *nothing durable, by us or our providers, under any configuration we control* — which this design achieves.

### 4.2 Transport & headers

TLS everywhere: CloudFront `redirect-to-https` + TLSv1.2_2021 minimum; origins HTTPS-only (S3 via OAC, Function URL and API GW are TLS-native); Bedrock over TLS. House `aws_cloudfront_response_headers_policy` (doc 10 §3.5): HSTS with preload, `X-Content-Type-Options: nosniff`, `X-Frame-Options: DENY`, referrer-policy, Permissions-Policy, and a hand-written CSP:

```
default-src 'none'; script-src 'self'; style-src 'self'; img-src 'self' data:;
font-src 'self'; connect-src 'self'; manifest-src 'self';
base-uri 'none'; form-action 'self'; frame-ancestors 'none'
```

`connect-src 'self'` works because the API is same-origin behind CloudFront — the CSP itself then guarantees the SPA can't exfiltrate conversation content to any third party, which is a nice auditable property for an open-source privacy product.

### 4.3 Prompt-injection surface

Small by construction — no retrieval, no web tools, no third-party content; the only untrusted input is the user's own text (doc 11 §4.4). The one place model-mediated text becomes an *artifact* is the PDF, and §2.4 step 3 is the containment: sanitize to plain WinAnsi strings, allow-list field IDs from the field map, schema/enum/length validation on every value, and the human confirm screen before generation. Conversation text can never become executed anything — only escaped strings in AcroForm fields and JSON in a schema-validated envelope. Operator text stays in `system`; user text never concatenates into system blocks (also a cache requirement).

### 4.4 Abuse protection for an unauthenticated public LLM endpoint

This is the classic "free LLM proxy" target. Layered v1 posture:

1. **WAF (CLOUDFRONT scope, us-east-1)** on the distribution: a rate-based rule (start: **100 requests / 5 min / IP** across `/api/*` — a legitimate session peaks well under that; tune from metrics), `AWSManagedRulesCommonRuleSet`, and `AWSManagedRulesAmazonIpReputationList`. ~$8–10/month fixed (§6).
2. **Structural caps** (§2.3): ≤100 messages/session, ≤2,000 chars/message, ≤300 KB body, ≤3 tool iterations, `max_tokens` 1024/4096. Worst-case spend per session is therefore bounded at roughly $0.50 regardless of client behavior.
3. **Reserved concurrency** as blast-radius ceiling: chat Lambda 20, pdf Lambda 5. At full saturation that caps Bedrock throughput at a knowable ceiling; legitimate concurrent sessions up to ~hundreds still fit (a session is idle most of the time).
4. **Spend telemetry + alarms:** CloudWatch alarms in us-east-1 on `AWS/Bedrock` `InputTokenCount`/`OutputTokenCount` daily sums (thresholds ≈ 3× expected volume), plus an AWS Budget on the account with alerts at $50/$150/$400. All alarm → SNS → email.
5. **Kill switch runbook** (in-repo `RUNBOOK.md`): one command sets chat reserved concurrency to 0 (`aws lambda put-function-concurrency --reserved-concurrent-executions 0`); one Terraform toggle flips the WAF default action to Block. Practice both once.
6. **API GW throttling** per route (house pattern) protects the pdf route; direct-to-`execute-api` bypass of CloudFront is an accepted v1 risk there (subterrans accepts it too) since the route is throttled and the expensive endpoint (chat) is bypass-proof via OAC+IAM.

**Hardening path, in order, deploy-on-evidence:** (a) WAF **Challenge** action (silent JS challenge — no user friction) on `/api/*` for IPs exceeding a soft rate; (b) `AWSManagedRulesBotControlRuleSet` (+$10/mo); (c) CAPTCHA action or Turnstile at session start — last resort, real friction for stressed users filling medical forms; (d) signed session tokens (CloudFront-issued, short-TTL) if scripted farming appears. CAPTCHA is deliberately **not** in v1: the audience is caregivers and sick employees, the cost ceiling per abusive session is ~$0.50, and the alarms + kill switch bound the tail.

### 4.5 Dependency & licensing check (AGPL-3.0 repo)

All runtime deps are AGPL-compatible: React/Vite/Tailwind/zod/esbuild (MIT), `@cantoo/pdf-lib` (MIT), `@anthropic-ai/bedrock-sdk` and `@anthropic-ai/sdk` types (MIT), AWS SDK v3 (Apache-2.0), Vitest/Playwright (MIT/Apache-2.0). The one flagged incompatibility — pdftk-java, GPL-2.0-only — was already rejected on merits (doc 12 §2). The pinned DOL PDFs are US-government works (public domain), fine to redistribute in-repo. Add a `licenses` CI step (`pnpm licenses list` audit against an allow-list) so a future dep can't sneak in a copyleft conflict silently. AGPL §13 note: the network-use clause is satisfied by the public repo plus a footer "Source" link pinned to the deployed commit SHA (the deploy workflow injects `VITE_COMMIT_SHA`).

---

## 5. Infra & CI/CD

### 5.1 Repo layout

Single public repo, pnpm workspaces (the wynding-era monorepo call applies: server and client share the schema/state code — doc 10 §3.12):

```
fmla-helper/
├── apps/web/                  # Vite React SPA
├── packages/core/             # Zod schemas (single source of truth: tool input, output_config, validation),
│                              #   FormState + merge/patch logic, business rules, sanitizer, semantic field keys
├── packages/pdf/              # fill module (isomorphic: Lambda now, browser later), briefing sheet,
│   └── forms/wh380e/2020-06/  #   fieldmap.json + pinned WH-380-E.pdf (sha256 recorded) — same for wh380f
├── packages/llm/              # provider boundary (client.ts), prompt assembly (byte-frozen blocks), runTurn, extract
├── infra/
│   ├── lambdas/               # src/chat.ts, src/pdf.ts, src/lib/, build.mjs (esbuild, node22, one zip per handler)
│   └── main/                  # backend.tf → shared axpr-tofu-state, key fmla-helper/main/terraform.tfstate
│       ├── main.tf variables.tf outputs.tf backend.tf
│       ├── s3.tf cloudfront.tf acm.tf dns.tf waf.tf
│       ├── api.tf lambda.tf alarms.tf github-oidc.tf
├── evals/                     # replay fixtures, persona scripts, red-team suite, judge harness
├── .github/workflows/         # ci.yml, deploy.yml, forms-drift.yml (weekly), evals-nightly.yml
└── AGENTS.md  RUNBOOK.md
```

Plain pnpm workspaces without Turborepo to start (four packages; add turbo if the task graph earns it).

### 5.2 OpenTofu, per house convention (doc 10 §3.1–3.4)

- **No per-project bootstrap stack:** reuse the shared `axpr-tofu-state` bucket / `axpr-tofu-lock` table with key `fmla-helper/main/terraform.tfstate` — the small-project pattern (pollicious/fasterpack, doc 10 §4.2). Revisit a dedicated backend only if the project grows subterrans-shaped.
- Providers: `us-west-2` primary + `us_east_1` alias, with the verbatim house comment block; the alias now serves **two** tenants: the CloudFront ACM cert and the WAF Web ACL (CLOUDFRONT scope requires us-east-1).
- Default tags `Project = "fmla-helper"`, `Component = "website"`, `ManagedBy = "opentofu"` on both providers.
- `lambda.tf`: house pattern — esbuild via `build.mjs`, `null_resource` with source-hash trigger, `archive_file` per handler, `nodejs22.x`, 512 MB, explicit log groups (14-day retention). **Two IAM roles, not one** (doc 10 §3.10 blast-radius discipline): `fmla-helper-chat-role` and `fmla-helper-pdf-role`, each granting only Bedrock invoke on the Haiku model resources in us-east-1 (`bedrock:InvokeModel`/`InvokeModelWithResponseStream`; confirm the exact Mantle-endpoint action name against the Bedrock IAM reference when writing the policy — flagged UNVERIFIED in doc 11 §1.1 and still to be pinned at deploy time). No S3, no Dynamo, nothing else.
- `api.tf`: HTTP API, `$default` stage, per-route throttling, content-free access-log format. Plus the chat Function URL (`AWS_IAM`) and its CloudFront OAC + `lambda:InvokeFunctionUrl` policy scoped to the distribution.
- `cloudfront.tf`: house static-site setup (OAC S3, PriceClass_100, http2and3, IPv6, apex+www, Route53 aliases, CAA, security-headers policy with §4.2's CSP, SPA 403/404→`/index.html`) + the two API behaviors (§2.2).
- Applied manually from the laptop (`tofu init/plan/apply`); CI never runs Tofu (house rule). Lambda code also ships via `tofu apply` initially (subterrans pattern, doc 10 §4.4).

### 5.3 GitHub Actions

- **`ci.yml`** on every push/PR: `pnpm run verify` = prettier check + ESLint + `tsc --noEmit` + Vitest (unit + replay + **field-map guard**: pinned-PDF SHA-256 check, every fieldmap entry resolves to a real field of the right kind/on-values, full inventory snapshot match, golden fill with `/V` re-read assertions — doc 12 §5.3; + the ≥6,000-token cache-minimum prompt guard, §2.3) + build smoke. Least-privilege `permissions:`, `concurrency:` groups, `persist-credentials: false`, **all actions pinned to full commit SHAs** (wynding ADR 0009, doc 10 §3.11).
- **`deploy.yml`** on push to `main`, `environment: production`: OIDC-assume `fmla-helper-github-deploy` (trust policy on the `environment:production` sub claim) scoped to two-pass `aws s3 sync` (immutable hashed assets / 60 s HTML) + one distribution invalidation — nothing else. Repo variables from `tofu output`. Post-deploy **Playwright smoke** against production: page loads with expected headers/CSP; one real chat turn asserts SSE tokens arrive and a `turn` event carries FormState; one `/api/pdf` call from a fixture history asserts a valid `%PDF` payload with the expected AcroForm `/V`s (costs <$0.05 in tokens per run).
- **`forms-drift.yml`** weekly: fetch both dol.gov PDFs, compare SHA-256 to pinned, open an issue on mismatch; never auto-adopt (doc 12 §5.4).
- **`evals-nightly.yml`**: scenario + red-team + judge suites live against Bedrock (doc 11 §6) — needs an OIDC role variant with Bedrock invoke; keep it a separate role from the deploy role.

---

## 6. Cost estimate

Model economics from doc 11 §5 (≈$0.17/completed form, abandoned siblings ≈$0.06; "1,000 completed + abandoned ≈ $200–280/mo"). Bedrock cross-region call from us-west-2 adds only data transfer (cents). Monthly, at completed-forms volume:

| Line | 100 forms | 1,000 forms | 10,000 forms |
|---|---|---|---|
| Bedrock (Haiku, cached; incl. abandoned sessions) | $20–28 | $200–280 | $2,000–2,800 |
| Lambda (chat streams ~30×8 s×512 MB + pdf ~1×15 s per form) | <$1 | $3–6 | $30–55 |
| API Gateway HTTP API ($1/M requests; ~2 req/form on it) | <$1 | <$1 | ~$1 |
| CloudFront (1 TB/mo free tier; ~1–2 MB/form + assets) | $0 | $0 | $0–3 |
| WAF ($5 ACL + 3 rules + $0.60/M req) | ~$9 | ~$9 | ~$10 |
| CloudWatch (content-free logs, metrics, alarms) | $1–3 | $2–5 | $8–15 |
| Route53 + S3 + ACM | ~$1 | ~$1 | ~$1 |
| **Total** | **≈ $32–42** | **≈ $215–300** | **≈ $2,050–2,900** |

Read: fixed floor ≈ $11/month; the model is 90–95 % of cost at every scale; fully-loaded cost per completed form ≈ **$0.25–0.30** and mildly *falls* with scale (shared prefix cache, fixed costs amortize). No cost-driven design compromises needed (doc 11 §5.2), but the §4.4 caps are what keep this table true under abuse.

---

## 7. MVP build plan

Ordered; each milestone lists acceptance criteria (AC) and rough size. **M0–M6 build and test entirely locally with no AWS account** — the only exceptions are *recording* live fixtures (M3/M4, runnable from the laptop with rob's credentials) and everything from M7 on.

| # | Milestone | AC | Size | Local-only? |
|---|---|---|---|---|
| M0 | **Repo scaffolding** — pnpm workspaces, TS configs, Prettier/ESLint flat, Vitest, `verify` script, `ci.yml` skeleton (SHA-pinned actions) | `pnpm run verify` green in CI on a hello-world of each package | S (0.5–1 d) | ✅ |
| M1 | **Field-map JSON + PDF fill module + golden tests** — build `fieldmap.json` for both forms from doc 12 Appendices A/B (byte-exact names + widget rects), fill module incl. group-select helper, multiline forcing, F-form shared-field overlay, read-only marking, briefing-sheet page | Golden fills for an E and an F persona pass `/V` re-read assertions; inventory snapshot + SHA guard green; rendered sample manually opened in Acrobat Reader (doc 12 QA step); briefing page renders | M (2–3 d) | ✅ (no AWS, no model) |
| M2 | **Schema + FormState core** — Zod single source of truth (tool input / output_config / validation), status-object pattern, merge/patch, business rules, sanitizer | Unit suite covers status⇔value coherence, date/cross-field rules, length caps vs fieldmap, sanitizer strips control chars + non-WinAnsi | M (2 d) | ✅ |
| M3 | **Chat turn loop + replay harness** — `client.ts` provider boundary, `runTurn` with tool loop, allow-list logger, SSE framing; recorded-fixture replay tests (prompt-hash-guarded, doc 11 §6.2) | Replay suite deterministic and green offline; live smoke script completes a 3-turn synthetic interview with ≥1 validated patch and correct cache-read usage numbers | M (2–3 d) | ✅ replay / laptop-creds to record |
| M4 | **Extraction + validation fallback** — structured-outputs call, retry-then-FormState-floor logic (doc 11 §3.3) | Fixture replays for clean pass, retry pass, and fallback path; never-emit-unvalidated invariant tested | S–M (1–2 d) | ✅ replay / laptop-creds to record |
| M5 | **System prompt + knowledge base** — distill research docs into the four byte-frozen blocks (doc 11 §2.1): guardrails, FMLA knowledge (01/04/06), field reference (02/03), interview policy + crisis protocol; process coaching from doc 04 §12 (15-day clock, incomplete-beats-nothing, cure rights) | Rendered prefix 15–25 K tokens, ≥6,000-token CI guard green, zero per-session bytes in system text; crisis protocol present verbatim | M (2–3 d, content-bound) | ✅ authoring / live tuning later |
| M6 | **Frontend SPA** — chat with streaming, progress checklist, review/confirm screen with source quotes, PDF download + briefing toggle, disclaimers, crisis banner keyword screen, "Delete everything", sessionStorage mirror; local dev harness (small Node server wrapping the handler functions behind Vite proxy) | Playwright e2e against the harness with replayed model fixtures: full interview → confirm → PDF downloads and opens; a11y pass (axe) on the chat + review screens | L (4–6 d) | ✅ (harness + fixtures) |
| M7 | **Infra + deploy** — Tofu stack (§5.2), WAF, alarms, OIDC roles, deploy workflow, prod Playwright smoke; set `data_retention_mode: none` and verify; check us-east-1 Bedrock quotas (doc 11 §1.5) | `tofu apply` clean; smoke green on prod; alarm test-fires to email; kill-switch rehearsed; retention mode confirmed in console | M (2–3 d) | ❌ AWS |
| M8 | **Evals** — scenario suite from research/05, red-team + crisis suite, LLM judge, nightly workflow (doc 11 §6) | All 17 scenarios ≥ target field accuracy with **zero fabricated `provided` fields**; crisis class 100 %; regression gate wired | M–L (3–5 d) | ❌ live model |
| M9 | **Hardening** — rate-limit tuning from real WAF metrics, cache pre-warm if turn-1 TTFT warrants (doc 11 §5.3), forms-drift workflow, license-audit CI step, RUNBOOK, privacy page copy | Hardening-path checklist (§4.4) triaged with explicit defer/adopt decisions | M (2–3 d) | mixed |

Critical path: M0→M2→M3→M4 and M0→M1 in parallel; M6 needs M3's fixtures; M8 builds on docs 01/05. Roughly **3–4 solo weeks** to a hardened v1.

---

## 8. Open questions for rob

1. **Domain name** — nothing reserved yet; needed at M7 for ACM/Route53 (`fmlahelper.axpr.net`? a standalone .org given the audience?).
2. **AWS Organization / SCP?** If the account sits in an Org, add the `bedrock:DataRetentionMode` SCP so retention-mode `none` is *enforced*, not just configured (doc 11 §1.6). If not, is creating one worth it for this guarantee?
3. **WAF budget & CAPTCHA appetite** — v1 posture is ~$9/mo and no CAPTCHA (§4.4); confirm the hardening trigger (e.g., "add Challenge at >$X/day anomalous spend").
4. **"Email me my PDF" later?** Genuinely in tension with ephemerality: it puts PHI into SES/delivery infrastructure and mail-provider retention. Recommend keeping it permanently out and offering "download again from your still-open session" instead — but it's a product call worth making explicitly now, because users will ask.
5. **Analytics posture** — subterrans carries analytics tokens; this product arguably should have **none** (or content-free self-hosted page counts at most). The §4.5 CSP currently makes third-party analytics impossible by construction — keep it that way?
6. **Form re-issue monitoring ownership** — the weekly drift workflow opens an issue on a DOL re-issue (likely soon; OMB date already lapsed, doc 12 §5). Who commits to the manual response (new fieldmap, QA, revision bump) and on what SLA — days or weeks?
7. **sessionStorage default** — proposed ON with a "Delete everything" button (§2.1); flip to memory-only-with-refresh-warning if you want the purest posture at real UX cost.
8. **Briefing sheet default** — proposed appended-by-default with an omit toggle (doc 12 §3); confirm, including whether the provider-contact block should be pre-filled as the courtesy docs 02/03 permit.
9. **State backend** — shared `axpr-tofu-state` assumed (§5.2); dedicated `fmla-helper-tofu-state` only if you expect this to grow subterrans-sized.
10. **User feedback channel** — any thumbs-up/down or "report a problem" feature stores user-authored content somewhere; if wanted, it must be a GitHub-issues link or an explicitly-consented, content-free rating, not a transcript capture. Default: GitHub link only.
