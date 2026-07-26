# Site Layout and Product Posture

Records three product decisions (rob, 2026-07-26) and the site information architecture
that follows from them.

## Decisions

1. **No eligibility screening.** The tool does not ask questions to determine — or
   guess at — whether the user is covered by FMLA. Eligibility is *education only*,
   living in `/learn`. The wizard's job starts from "I need to file this form" and
   ends at a filled, ready-for-signature PDF. Rationale: eligibility determinations
   belong to the employer/DOL; guessing adds liability surface and no user value the
   content pages can't provide. Informational callouts inside the wizard ("FMLA
   generally applies to employers with 50+ employees — unsure? read this") link out
   but never gate progress.
2. **Educate and transcribe.** The tool explains what the form asks and transcribes
   what the user tells it. It never determines, certifies, advises a strategy, or
   claims an outcome. This is the product's legal posture as much as its UX posture —
   copy throughout the site must hold this line (see
   [21-governance-compliance.md](../21-governance-compliance.md)).
3. **Accessibility is baked in, not bolted on.** WCAG 2.1 AA is an acceptance
   criterion on every frontend milestone, not a hardening task.

## Site tree

```
/                             Home — what it is, who it's for, trust signals, "Start" CTA
├── /wizard                   THE TOOL (SPA; strictly ad-free; no third-party scripts)
│     assent                  clickwrap screen (checkbox + "By clicking 'Start my form,'
│                             you agree…" + CT health-data consent line; repeated at
│                             download — Meyer v. Uber pattern, see 21-governance §6)
│     start                   free-text "what's going on?" box → tier-1 triage assist
│     form-select             WH-380-E vs WH-380-F (own condition vs family member)
│     people                  employee / employer / provider identity fields
│     leave-shape             continuous / intermittent / reduced-schedule triage ladder
│     condition-coaching      frequency-duration language assist (tier-1), episode history
│     review                  every field shown for explicit user confirmation
│     download                filled PDF + provider briefing sheet + next-steps checklist
├── /learn                    CONTENT LIBRARY (static, generated from research docs; ads OK)
│     /learn/fmla-basics                      ← research/01
│     /learn/eligibility                      ← research/01 (education only — see Decision 1)
│     /learn/leave-types                      ← research/01
│     /learn/forms/wh-380-e  /wh-380-f        ← research/02, /03 field guides
│     /learn/forms/wh-381  /wh-382            what employees receive from employers
│     /learn/process                          deadlines, cure rights, recertification ← research/04
│     /learn/conditions/<slug>                17+ condition pages ← research/05 — the SEO engine
│     /learn/mistakes                         ← research/06
│     /learn/glossary                         ← research/01 glossary
├── /for-providers            one-pager: the briefing sheet + 5-minute completion guide
├── /about                    who/why, open source, funding model, sources & review process
├── /privacy                  the ephemeral promise, spelled out precisely
├── /health-data-privacy      separate Consumer Health Data Privacy Policy — REQUIRED as its
│                             own page with its own homepage link (RCW 19.373.020; see
│                             21-governance-compliance.md §3)
├── /terms                    clickwrap ToS (see 21-governance-compliance.md §6.3)
├── /donate
└── /faq
```

Notes:
- The wizard has **no eligibility step** — `start` flows directly to `form-select`
  (the triage assist can pre-select the branch from the narrative).
- `/learn` pages are statically generated at build time from the Track A research
  docs, each date-stamped ("current as of…") and cited to primary sources — the
  citations are the E-E-A-T signal YMYL rankings require, and the review-cadence
  hook for when DOL re-issues forms.
- `/for-providers` is a differentiator: the receiving clinician gets a URL that
  explains the briefing sheet and speeds their part of the job.
- Ads appear only under `/learn` (and never on a page that collects input) —
  policy-mandated, not just preference; see 20-competitive-landscape.md §5.

## Accessibility requirements (WCAG 2.1 AA, baked in)

Applies to the wizard first, content pages second:

- **Structure:** semantic HTML stepped form; one question-group per step; real
  `<label>`s and fieldset/legend groupings; landmarks; logical heading order.
- **Keyboard:** every interaction operable without a mouse; visible focus; focus
  moved to the step heading on step change; no keyboard traps.
- **Errors:** validation messages programmatically associated with fields
  (aria-describedby), announced via live region, never color-only.
- **Timing:** no session timeouts inside the wizard (state is client-held anyway);
  warn before anything that could discard state.
- **Presentation:** 4.5:1 contrast minimum, 200% zoom without loss, reduced-motion
  respect, target sizes on touch.
- **Language:** already targeting 6th–8th-grade reading level (research/eng/11 §2);
  externalize all strings from day one so translation is a content task, not a
  refactor. `lang` attributes correct throughout.
- **Testing:** axe-core in CI on every wizard step + Playwright keyboard-only run
  of the full flow as part of the house `verify` script; periodic manual
  screen-reader passes (VoiceOver at minimum) before releases.
- **PDF output:** the filled AcroForm retains the DOL form's own structure; the
  appended provider briefing sheet must be generated as tagged, readable PDF
  content (verify pdf-lib capabilities during M1; if tagging is impractical, the
  briefing content must also be available as an accessible HTML page).

## Changes rippling into earlier docs

- 13-architecture.md M4 (frontend): wizard UI replaces chat-first UI; axe-core +
  keyboard-run acceptance criteria added; eligibility screener removed from scope.
- 14-wizard-cost-model.md tier 0: "eligibility screener" is out of the wizard; the
  cost model is unchanged (it was $0-marginal either way).
- The tier-2 chat escape hatch remains, reachable from any wizard step.
