# Wizard-First Design and Revised Cost Model

**Context.** The v1 design in [13-architecture.md](13-architecture.md) assumed a fully
conversational flow: ~30 chat turns against a ~20K-token cached system prompt, modeled
at **~$0.17 per completed form** ([11-claude-integration.md](11-claude-integration.md) §5).
The ~$0.50 figure in doc 13 is the *abuse ceiling* — the hard cap (turn limits + token
caps) that bounds what a hostile or runaway session can ever cost — not the expected
cost. Rob's target: **≤ $0.10 worst case, low single-digit cents typical**, so limited
advertising can cover costs. This doc shows how a wizard-first design gets there.

## Why chat is expensive here

The $0.17 is almost entirely a *turn-count* problem. Each of ~30 turns re-reads the
20K cached prefix (cheap per-read, but 30×), grows an uncached history suffix, and
generates a few hundred output tokens at $5/MTok. The model is being used as the
*container* for the whole interview, when most of the interview is deterministic.

The Track A research makes this concrete: the leave-type triage ladder
([05-condition-scenarios.md](../05-condition-scenarios.md)), the eligibility tests
([01-fmla-overview.md](../01-fmla-overview.md)), the who-fills-what split and every
field's semantics ([02](../02-wh380e-field-guide.md)/[03](../03-wh380f-field-guide.md)),
and the process coaching ([04](../04-certification-process.md)) are all fixed,
enumerable knowledge. Nothing about "which form do I need?" or "what's your employer's
address?" requires a language model at runtime.

## Three-tier interaction design

**Tier 0 — deterministic wizard + static content ($0 marginal).**
A stepped form flow handles: eligibility screener (with the "this doesn't determine
your rights" caveat), E-vs-F form selection, family-relationship gating (F only),
employer/employee/provider identity fields, dates, leave-shape triage (the intake
ladder from doc 05 §cross-cutting rendered as branching questions), and per-question
"What does this mean?" expanders. The expander copy is **generated at build time**
from the Track A docs — LLM at build time is free at runtime. This tier alone can
produce a correctly pre-filled Section I/II PDF plus the process-coaching checklist
(15-day clock, keep copies, cure rights).

**Tier 1 — bounded single-shot LLM assists (~$0.01 each).**
Small, task-specific calls with slim prompts (3–6K tokens each, not the 20K
everything-prefix), strict structured outputs, no conversation state:
- *Narrative triage*: "describe what's going on in your own words" → serious-health-
  condition category + suggested leave shape + which wizard branch to enter.
- *Frequency/duration coach*: elicited episode history → honest estimate language in
  the form's own "N times per week/month, lasting X days" structure (the one place
  the research says wording quality really decides outcomes).
- *Provider briefing sheet*: wizard state JSON → the appended summary page.
Cost basis: ~5K input × $1/MTok + ~800 output × $5/MTok ≈ **$0.009/call**. These
prompts sit below Haiku's 4,096-token cache minimum or near it; at this size caching
is optional — uncached input on a 5K prompt is $0.005, immaterial.

**Tier 2 — full chat, opt-in and capped (~$0.10–0.15).**
The doc-11 conversational agent survives as an escape hatch ("I'm not sure the wizard
fits my situation") with a tighter turn cap (15–20, not 30) since the wizard has
already collected the structured facts. Entry points: triage-call low confidence, or
explicit user choice.

## Blended cost

| Mix assumption | Tier 0 only | Tier 1 (avg 2.5 calls) | Tier 2 | Blended/session |
|---|---|---|---|---|
| Conservative | 60% × $0 | 35% × $0.023 | 5% × $0.13 | **~$0.015** |
| Assist-heavy | 40% × $0 | 50% × $0.023 | 10% × $0.13 | **~$0.025** |
| Everyone uses everything | — | 100% × $0.03 | +20% × $0.13 | **~$0.056** |

Typical sessions land at **1.5–2.5¢**; even the pathological "every visitor uses every
assist and a fifth fall through to chat" case stays under 6¢. The abuse ceiling also
shrinks: tier-1 calls are single-shot (nothing to loop), and tier-2's tighter caps put
the worst-case session near **$0.20–0.25**, with WAF rate limits in front of it.

Fixed costs are unchanged from doc 13 (~$25–35/mo floor: CloudFront, WAF, Route53) and
dominated by model spend only above ~1,000 sessions/mo.

## Does advertising cover 2¢/session?

Rough benchmarks (to be verified in [20-competitive-landscape.md](../20-competitive-landscape.md)
— treat as directional until then): programmatic display on niche health/legal content
runs on the order of $5–25 RPM. A wizard session spanning several pages could show a
few impressions — call it $0.01–0.05/session revenue. That comfortably clears 2¢ of
cost and clearly does not clear 17¢, which is the whole argument for wizard-first.

**Placement constraint (product integrity):** no ads inside the wizard itself — people
are typing health details there, and both ad-network policy and basic trust argue
against remarketing pixels on those pages. Monetize the *surrounding* informational
content (the SEO articles the Track A research can be turned into), keep the tool
chrome clean. A donations link and (later) vetted sponsorship are likely better
$/visitor than display ads anyway; the competitive-landscape doc will benchmark this.

## What the wizard gives up, and mitigations

- *"Just talk to me" magic*: mitigated by putting the free-text narrative box first —
  the tier-1 triage call routes users into the right wizard branch, so it still
  *feels* like it listened.
- *Odd situations*: tier-2 chat remains for genuinely messy cases.
- Non-obvious upsides: a wizard is more accessible (screen readers, low typing burden,
  translatable strings), more predictable legally (fewer hallucination surfaces — the
  legal statements are reviewed static copy, not generated per user), and testable
  with plain unit tests instead of model evals for most of the flow.

## Impact on the build plan

Doc 13's milestones survive with re-ordering: the PDF fill module (M1) and field maps
are unchanged; M5's system-prompt distillation shrinks into three per-task prompts
plus build-time content generation; M8's eval suite gets *smaller* (17 scenarios still
drive the triage-call evals, but most of the flow becomes deterministic tests). The
frontend milestone grows (wizard UI > chat UI). Net schedule roughly a wash; runtime
cost drops ~10×.
