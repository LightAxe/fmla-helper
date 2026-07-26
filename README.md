# fmla-helper

A website that helps patients, caregivers, and healthcare providers understand and
correctly fill out FMLA (Family and Medical Leave Act) forms.

FMLA certification forms — especially **WH-380-E** (employee's own serious health
condition) and **WH-380-F** (care for a family member) — are confusing, and mistakes
routinely cause denied or delayed leave. This project provides a guided chat
(powered by Claude Haiku over API) that interviews the user about their situation,
explains what the form is actually asking, and then generates a filled-out,
ready-for-signature form.

## Status

**Research phase.** See [`research/`](research/README.md) for:

- A deep, sourced field guide to the FMLA certification forms, leave types
  (continuous, intermittent, reduced schedule), condition-by-condition scenarios,
  and common mistakes that get forms bounced.
- Engineering research: agent/LLM integration design, PDF form generation, and an
  AWS server-side architecture.

## Privacy posture

Conversations necessarily involve health details. The design goal is **ephemeral by
default**: no health information is persisted server-side; the conversation and the
generated PDF exist only for the duration of the session.

## Not legal or medical advice

This tool explains forms and drafts paperwork for review. It is not a law firm or a
healthcare provider, and its output is not legal or medical advice. The medical
certification sections of FMLA forms must be completed and signed by a health care
provider.

## License

[AGPL-3.0](LICENSE)
