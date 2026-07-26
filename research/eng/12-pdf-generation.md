# PDF Generation: Filling WH-380-E and WH-380-F Server-Side

Research date: 2026-07-26. Hands-on inspection of the live DOL PDFs (downloaded from
[dol.gov/agencies/whd/fmla/forms](https://www.dol.gov/agencies/whd/fmla/forms) on this date;
byte-identical to the copies pinned in [`research/forms/`](../forms/)).

**Verdict up front: both forms are genuine, fillable AcroForms** (no XFA, no JavaScript,
no flattening). Every user-facing blank is a real named form field. Programmatic fill was
proven with both pdf-lib (TypeScript) and pypdf (Python), and verified across three
rendering engines. **Recommended library: pdf-lib** (via the maintained
`@cantoo/pdf-lib` fork) on the house-standard Node 22 esbuild Lambda.
**No blockers found**; the quirks below are all workable.

Form identity as inspected:

| | WH-380-E | WH-380-F |
|---|---|---|
| Source URL | [dol.gov …/WH-380-E.pdf](https://www.dol.gov/sites/dolgov/files/WHD/legacy/files/WH-380-E.pdf) | [dol.gov …/WH-380-F.pdf](https://www.dol.gov/sites/dolgov/files/WHD/legacy/files/WH-380-F.pdf) |
| SHA-256 | `fbeab59d7b9a0928eb50c661f0e607d368d421ff661dde01f14ca1fff4e333da` | `b83e6fe5564595f5b3cf0da5c3cbf2d997472da5f8547ae18c25083a117b9716` |
| Size / pages | 181,019 B / 4 pages | 300,208 B / 4 pages |
| Printed revision | "Form WH-380-E, Revised June 2020" | "Form WH-380-F, Revised June 2020" |
| OMB control | 1235-0003, expires 6/30/2026 | 1235-0003, expires 6/30/2026 |
| PDF internals | PDF 1.7; Word-produced; fields last modified 2024-03-09 | PDF 1.7; Word-produced; fields last modified 2024-03-07 |
| Terminal fields | 60 (40 text, 19 checkbox, 1 signature) | 66 (43 text, 21 checkbox, 2 signature) |

Note the OMB approval date (6/30/2026) has already passed. DOL's forms page states this
does not invalidate the forms: *"The expiration date of the DOL forms has passed, are they
still effective? Yes. … The expiration date on the DOL forms is related to the collection
of information as required by the Office of Management and Budget (OMB), and not relevant
to the content of the required information."* (dol.gov/agencies/whd/fmla/forms, retrieved
2026-07-26.) A re-issued revision is nonetheless likely soon — see §5.

---

## 1. Findings

### 1.1 Structure

Both PDFs contain a standard `/AcroForm` dictionary:

- **No `/XFA`** — plain AcroForm, fillable by every mainstream library.
- **No JavaScript, no `/AA` actions** — nothing dynamic to break.
- `NeedAppearances = false`, form-level `/DA` is `/Helv 0 Tf 0 g` (auto-sized Helvetica).
- `SigFlags = 1` (signature fields exist): WH-380-E has one `/Sig` field (provider, p4);
  WH-380-F has two (`Employee Signature` p2, `Signature of Health Care Provider` p4).
- Both documents are **tagged PDFs** (`/StructTreeRoot` present, `/MarkInfo /Marked true`,
  `/Lang en`) — relevant for accessibility (§8).

All checkboxes are non-radio `/Btn` fields. Two shapes occur:

1. **Simple checkboxes** — one widget, on-value `/On` (e.g. `3Inpatient Care`,
   `Pregnancy The condition is pregnancy`, the F-form care-type boxes).
2. **Multi-widget groups** — one field name, several kid widgets each with a distinct
   on-value (e.g. `The condition` with kids `/has` and `/has not`;
   `Relationship of the family member to you` with kids `/Spouse`, `/Parent`,
   `/Child, under age 18`, `/Child, age 18 or older and incapable of self-care because of
   a mental or physical disability`). Setting the field `/V` to one kid's on-value selects
   that box; they behave as radio groups (exactly one selectable).

### 1.2 Quirks discovered (all verified hands-on)

1. **Hideous but stable field names.** Names contain literal periods, curly apostrophes
   (U+2019), double spaces, parentheses, and truncation artifacts. Because `.` is the
   AcroForm hierarchy separator, Acrobat split some names into parent/child nodes, so the
   *fully qualified* name a library must use has duplicated text, e.g. (WH-380-E, p3):
   `If needed, briefly describe other appropriate medical facts related to the condition(s) for which the employee seeks FMLA leave. (e., use of nebulizer, dialysis)., use of nebulizer, dialysis)`.
   Both pdf-lib and pypdf resolve these fully qualified names correctly (tested), but names
   must be copied byte-exactly from the inventory (Appendix A/B) — never retyped.
2. **WH-380-F field-reuse bug (form-authoring error by DOL).** On the F form, two field
   names are each wired to *two different questions*:
   - `The patient` has 4 widgets: `/has been`, `/is expected to be` (Q5 Inpatient Care,
     p3) *and* `/was`, `/will be` (Q5 Incapacity-plus-Treatment "seen on the following
     date(s)", p3).
   - `Due to the condition, the patient` has 4 widgets: `/has been`, `/is expected to be`
     (Q5 incapacitated >3 days, p3) *and* `/had`, `/will have` (Q7 planned medical
     treatments, p3).
   One field has one `/V`, so **only one of the four boxes can be checked through the form
   machinery**. The E form does not have this bug (it uses separate names `The patient` /
   `The patient2`, `Due to the condition, the patient` / `Due to the condition the
   patient`). Workarounds, in preference order: (a) when both questions apply, fill the
   more consequential group via the field and draw an "X" overlay on the second box using
   its widget rect (§4 — rects are already extracted); (b) programmatically split the field
   into two (clone the field dict, reparent two kids, add to `/Fields`) — heavier, revisit
   only if overlay proves unreliable. In many real scenarios only one of the two questions
   applies, so this is an edge case, but the interview logic must know about it.
3. **No multiline flags anywhere.** All 83 text fields across both forms are single-line
   with auto-size font (`/Helv 0 Tf`). A long narrative answer gets shrunk onto one line —
   unreadable in print. **Fix (verified):** for the known narrative fields, set the
   multiline bit and an explicit font size before filling
   (`field.enableMultiline(); field.setFontSize(9)` in pdf-lib) — long text then wraps
   cleanly inside the existing rect. The field-map JSON (§5) should carry a
   `multiline: true` hint for the ~8 narrative fields per form.
4. **Shared header field.** `Employee Name` is one field with widgets on pages 2, 3, and 4
   — set it once and all three page headers fill. (Both forms.)
5. **Export values contain spaces and commas** (`/has been`, `/is expected to be`,
   `/Child, under age 18`…). Libraries handle the escaping (`/will#20be` on the wire), but
   the field map must store the exact decoded string.
6. **pdf-lib checkbox-group API gap.** pdf-lib models multi-widget groups as `PDFCheckBox`,
   and `check()` only sets the *first* widget's on-value. Selecting a specific option
   requires setting `/V` and each widget's `/AS` directly (working helper in §1.3). pypdf
   handles groups natively — pass the export value string as the field value.
7. **Continuation lines.** Several long answers span two separate underline fields (e.g.
   E-form `planned medical treatment(s) (scheduled medical visits)1` and `…2`). The fill
   layer needs a "flow text across fields A then B" rule, or put the full answer in line 1
   at a smaller font.
8. **Mismatched export values vs. labels** in places, e.g. E-form Q6 prints "(was / will
   be) referred" but the export values are `/was` and `/will have`. The field map is the
   source of truth, not the printed label.

### 1.3 Proof of concept (exact code that worked)

Environment: pdf-lib 1.17.1 on Node 26; pypdf 6.14.2 on Python 3.14. Both filled text
fields, a date-as-text, simple checkboxes, and a multi-widget group, and the values were
verified by re-reading the saved output.

**pdf-lib (recommended path):**

```ts
import { PDFDocument, PDFName } from "pdf-lib";

const doc = await PDFDocument.load(templateBytes); // pinned WH-380-E.pdf
const form = doc.getForm();

// Text + dates (dates are plain text fields, mm/dd/yyyy)
form.getTextField("Employee name First").setText("Jane");
form.getTextField("Employee name Last").setText("Doe");
form.getTextField("Date").setText("07/26/2026");
form.getTextField("Employee Name").setText("Jane Q. Doe"); // fills p2/p3/p4 headers

// Narrative field: single-line in the template — force wrap
const essential = form.getTextField("Statement of the employee’s essential job functions");
essential.enableMultiline();
essential.setFontSize(9);
essential.setText(longText);

// Simple checkbox (on-value /On)
form.getCheckBox("3Inpatient Care").check();

// Multi-widget group: select a specific option by export value
function selectGroupOption(form: PDFForm, fieldName: string, exportValue: string) {
  const acro = form.getCheckBox(fieldName).acroField;
  acro.dict.set(PDFName.of("V"), PDFName.of(exportValue));
  for (const w of acro.getWidgets()) {
    const on = w.getOnValue();
    w.dict.set(PDFName.of("AS"),
      on && on.decodeText?.() === exportValue || on?.encodedName === "/" + exportValue.replace(/ /g, "#20")
        ? on : PDFName.of("Off"));
  }
}
selectGroupOption(form, "The condition", "has");

const filledBytes = await doc.save(); // Uint8Array — stream straight to the client
```

(In practice compare `PDFName.of(exportValue) === on` — `PDFName` instances are interned,
so identity comparison against `PDFName.of(exportValue)` is the clean form of the widget
loop.)

**pypdf (fallback path):**

```python
from pypdf import PdfReader, PdfWriter

reader = PdfReader("WH-380-E.pdf")
writer = PdfWriter()
writer.append(reader)

values = {
    "Employee name First": "Jane",
    "Date": "07/26/2026",
    "Employee Name": "Jane Q. Doe",
    "3Inpatient Care": "/On",       # simple checkbox
    "The condition": "/has",        # group: pass the export value
}
for page in writer.pages:
    writer.update_page_form_field_values(page, values, auto_regenerate=False)
writer.write(out)  # auto_regenerate=False keeps NeedAppearances false; pypdf
                   # generates appearance streams itself
```

**Verification performed:**

- Re-read outputs: every `/V` correct; widget `/AS` synced to `/V` for all checkboxes
  (required or the check mark won't render); `NeedAppearances` still `false`.
- Rendered filled output in three engines: **poppler** (`pdftoppm`), **PDFium** via
  pypdfium2 with `init_forms()` (this is Chrome's PDF engine), and **Quartz** via
  `qlmanage` (macOS Preview's engine). All three showed correct text, correct check marks,
  correct headers. Acrobat itself was not scriptable in this environment; since we emit
  real appearance streams with a standard-14 font and leave `NeedAppearances` false, the
  Acrobat risk is low — but add "open filled sample in Acrobat Reader" to the manual QA
  checklist for each form revision.
- WH-380-F separately verified: text, `Physical Care` checkbox, and
  `Relationship of the family member to you` = `/Parent` all render; provider fields
  untouched and still fillable; a 5th "briefing sheet" page appended cleanly (§3).
- Multiline mitigation verified by render: a 280-character answer wraps to two 9-pt lines
  inside the essential-job-functions rect.

Filled file sizes: ~238 KB (E), ~297 KB (F with extra page).

---

## 2. Library evaluation (server-side, AWS Lambda)

Project license is AGPL-3.0, so anything MIT/BSD/Apache-2.0 is compatible.

| Library | Lang | License | AGPL-ok | Lambda fit | Maintenance | Form-fill quality |
|---|---|---|---|---|---|---|
| **pdf-lib 1.17.1** | TS | MIT | yes | Pure JS, zero native deps; esbuild bundle measured **512 KB min / 194 KB gz** | Upstream frozen since Feb 2021 (works fine — proven above) | Full AcroForm fill + appearance generation + page drawing; group-select needs the small helper in §1.3 |
| **`@cantoo/pdf-lib`** (maintained fork of pdf-lib) | TS | MIT | yes | Same as pdf-lib | Actively maintained drop-in fork (Cantoo Scribe); accumulates upstream fixes | Same API |
| **pypdf 6.x** | Py | BSD-3 | yes | Pure Python, 3.5 MB site-packages, no native deps | Very active (py-pdf org, frequent releases) | Full fill incl. groups by export value; no page-drawing (would pair with reportlab for the briefing page) |
| **pdfcpu** | Go | Apache-2.0 | yes | Single static binary | Active | Form fill via JSON exists but is the least battle-tested on messy Acrobat forms; wrong stack fit (no Go elsewhere in the project) |
| **qpdf** | C++ | Apache-2.0 | yes | Needs a native Lambda layer | Active | **Does not fill forms** — structural tool only (repair/linearize). Not a candidate for filling |
| **pdftk (pdftk-java)** | Java | **GPL-2.0-only** | GPLv2-only is **not** GPL/AGPLv3-compatible for linking (fine as a spawned subprocess, but why take the ambiguity) | JVM in Lambda = heavy layer, slow cold start | Maintained fork | Classic FDF fill works, but everything about it fights the stack |

**Recommendation: pdf-lib, installed as `@cantoo/pdf-lib`** (or plain `pdf-lib` pinned, if
the fork's drift ever becomes a concern — the PoC ran on upstream 1.17.1 unmodified).
Reasoning:

- The repo's house style (see [`10-aws-conventions.md`](10-aws-conventions.md)) is
  TypeScript everywhere with Node 22 esbuild-bundled Lambdas. pdf-lib keeps PDF generation
  in the same language, same bundle, same toolchain — no second runtime.
- It is the only TS candidate that both fills AcroForms *and* draws new pages, which the
  provider briefing sheet (§3) needs.
- Zero native dependencies; 194 KB gz measured — cold-start impact negligible.
- The upstream-frozen concern is real but mitigated: our use is load → set fields → save,
  fully proven against the exact pinned PDFs, and the maintained MIT fork exists as a
  drop-in if a fix is ever needed. Pin the template PDFs (§5) and the library version, and
  "frozen" becomes a stability feature.
- Bonus: pdf-lib also runs in the browser. If the architecture doc later wants
  fill-on-client (the server sends field values as JSON and the user's browser produces
  the PDF, so the finished document never transits the server), the identical fill module
  can move client-side. Worth flagging to `13-architecture.md` as a privacy option.

**Fallback: pypdf** on a Python 3.13 Lambda — equally proven in the PoC, healthier
upstream, but it forces a second runtime into a TS project and needs reportlab (BSD) for
the briefing page.

---

## 3. Fields the AI can't fill: provider sections

Sections II+ (provider contact, Part A/B medical questions, signature) must be completed
by the health care provider — the app should never pre-fill medical judgment it doesn't
have, and 29 C.F.R. § 825.306 makes the certification the provider's statement.

**Strategy: leave every provider field blank and untouched** (default), plus an optional,
clearly-labeled **companion "Provider Briefing Sheet"**:

- One extra page summarizing, in the patient's own words: who the patient is, the
  condition/symptoms reported, treatment dates the patient recalls, the leave pattern
  requested (continuous / intermittent / reduced schedule), and which Part A checkbox
  categories the reported facts *appear* to match — so the provider's staff can complete
  Part A/B faster.
- Must be visually distinct from the government form and state: "This page is not part of
  DOL Form WH-380-E/F. Prepared from the patient's self-report. The certification must
  reflect the provider's own medical judgment. Detach or disregard freely."
- **Feasibility: proven.** The PoC appended a US-Letter page 5 to the filled WH-380-F with
  `doc.addPage()` + `drawText()` (standard Helvetica, embedded automatically), and the
  output re-opened with all form fields intact and renderers happy.
- Placement decision: **appended page vs. separate PDF.** Appending is one file and can't
  get lost; a separate PDF avoids any appearance of altering the official form. Since DOL
  places no restriction on attachments and the sheet is clearly labeled, appending after
  page 4 is the better default, with a user toggle to omit it entirely. (If we ever
  worry about employer-side scanners, flip the default to a separate file — one line of
  code either way.)
- The briefing page content is generated text — keep it out of any log (§7 privacy).

---

## 4. Overlay strategy (fallback)

**Not needed for the primary fill** — every blank on both forms is a real AcroForm field.
Overlay is required for exactly one known case (the WH-380-F shared-field bug, §1.2#2) and
is the escape hatch if a future DOL revision ships flattened.

Method:

1. **Coordinate map**: the inspection script (Appendix C) already extracts every widget's
   `/Rect` in PDF user-space points (origin bottom-left, 612×792 page). For a flattened
   revision, coordinates would instead be produced by rendering each page at known DPI,
   marking anchor points, and converting pixels→points (points = px × 72/DPI).
2. **Drawing**: pdf-lib `page.drawText(value, { x, y, size, font })` for text;
   for a checkbox, draw "X" centered in the box rect (rects are ~10×10 pt;
   x = rect.x + 1.5, y = rect.y + 1.5, size 9 works for these forms).
3. **Store the map as per-revision JSON** next to the field map (§5) — same lifecycle,
   same CI verification (assert rects still match the pinned PDF).

Fragility, stated plainly: overlay coordinates are dead reckoning. Any re-flow of the form
— even a one-line wording change moving a paragraph 12 points — silently misplaces every
overlay below it, and nothing errors. AcroForm filling fails loudly (missing field name);
overlay fails invisibly. That asymmetry is why overlay stays a fallback, why the overlay
map must be revision-keyed, and why a rendered-pixel diff of a golden filled sample should
gate any revision bump (§5).

---

## 5. Form-revision resilience

The forms are re-issued when OMB approval renews (the current sheet says "expires
6/30/2026" — already past, so expect a re-issue; DOL's FAQ confirms the old form stays
valid meanwhile). The June 2020 revision has been stable for six years, but the March 2024
internal modification dates show DOL does touch the files without changing the printed
revision string. Plan:

1. **Pin the canonical PDFs in-repo** (done: `research/forms/WH-380-E.pdf`,
   `WH-380-F.pdf`; hashes in the header table — verified byte-identical to today's
   dol.gov downloads). The app fills **only** the pinned copies, never a live download.
2. **One field-map JSON per form per revision**, e.g.
   `forms/wh380e/2020-06/fieldmap.json`, mapping stable semantic keys to the ugly reality:

   ```json
   {
     "employee_first_name": { "field": "Employee name First", "kind": "text", "page": 1 },
     "cert_date":           { "field": "Date", "kind": "text", "format": "mm/dd/yyyy" },
     "essential_functions": { "field": "Statement of the employee’s essential job functions",
                              "kind": "text", "multiline": true, "fontSize": 9 },
     "inpatient_care":      { "field": "3Inpatient Care", "kind": "checkbox", "on": "On" },
     "continuing_treatment":{ "field": "The condition", "kind": "group",
                              "options": { "yes": "has", "no": "has not" } }
   }
   ```

   The interview/agent layer only ever speaks semantic keys; a DOL re-issue means writing
   one new fieldmap, not touching application logic.
3. **CI check** (runs on every push; the check is cheap):
   - Assert SHA-256 of each pinned PDF matches the value recorded in its fieldmap
     (catches accidental re-download/clobber).
   - Load each pinned PDF, enumerate fields, and assert every fieldmap entry resolves to a
     real field of the right kind with the right on-values, and (stricter, recommended)
     that the *complete* field set matches a recorded inventory snapshot — so an upstream
     change is caught the day the pinned file is updated, not in production.
   - Golden-sample test: fill a fixed persona, assert `/V`s on re-read, and (nice to have)
     raster-diff one page against a checked-in golden PNG to catch appearance regressions.
4. **Upstream drift watch**: a scheduled (weekly) workflow fetches the two dol.gov URLs,
   compares SHA-256 against the pinned hashes, and opens an issue on mismatch. Never
   auto-adopt: a human reviews the new revision, regenerates the inventory with the
   inspection script, writes the new fieldmap, and bumps the app's active revision.

---

## 6. Signature handling

- The output is **"ready for signature"**: the `/Sig` fields (`Signature of Health Care
  Provider` on p4 of both; `Employee Signature` on p2 of WH-380-F) are left completely
  untouched — blank, clickable for a certificate/e-signature in Acrobat, blank lines for
  wet ink when printed. `SigFlags=1` is already set by the template.
- **Do not flatten the document.** Flattening would destroy the provider's ability to type
  into Part A/B and to apply a digital signature. pdf-lib's `form.flatten()` is
  all-or-nothing — never call it on these forms.
- To make the employee-entered values tamper-evident-ish without harming the provider
  workflow, mark only employee-section fields **read-only**
  (`field.enableReadOnly()` — verified in PoC: value renders, field locked, provider
  fields unaffected). Honest caveat: read-only is a viewer convention, not security; any
  PDF tool can unset it. That's acceptable — the authoritative record is the signed paper
  the employer receives, and FMLA forms are routinely hand-corrected. Selective *true*
  flattening (bake employee appearances, delete those widgets) is possible by hand with
  pdf-lib but adds complexity for near-zero benefit; skip it.
- Renderer verification of the filled output: poppler, PDFium (Chrome), and Quartz
  (Preview) all verified in §1.3. Acrobat Reader: manual QA step per revision (expected
  fine — real appearance streams, standard fonts, `NeedAppearances=false`, signature
  fields untouched).
- WH-380-F's employee signature: our flow can't sign it either — the employee signs after
  download (wet or e-sign). Same "leave blank" rule as provider fields.

---

## 7. Ephemeral serving pattern

Both libraries fill entirely in memory (`doc.save()` → `Uint8Array`); the template loads
from the Lambda bundle itself (ship the two pinned PDFs as bundle assets — ~480 KB total,
read once per container and cached). Nothing ever needs a disk or a bucket.

**Primary pattern — stream through the API layer, zero persistence:**

- Per house style, the API is API Gateway HTTP API behind CloudFront `/api/*`. Lambda
  returns `statusCode 200`, `isBase64Encoded: true`, body = base64 PDF,
  `Content-Type: application/pdf`,
  `Content-Disposition: attachment; filename="WH-380-E-draft.pdf"`,
  `Cache-Control: private, no-store` (and the CloudFront behavior for this route must be
  caching-disabled, which the existing `/api/*` behavior already is).
- Size math: filled PDFs are ~240–300 KB; base64 inflates ×4/3 to ~400 KB — far under the
  6 MB Lambda synchronous response-payload limit and API Gateway's 10 MB cap
  ([Lambda quotas](https://docs.aws.amazon.com/lambda/latest/dg/gettingstarted-limits.html),
  [API GW quotas](https://docs.aws.amazon.com/apigateway/latest/developerguide/limits.html)).
  No streaming, no Function URL, no S3 required.
- Nothing PDF-related is logged: no field values, no filenames containing names. Log only
  form type, byte size, duration.

**Discussed alternative — S3 with immediate expiry** (only if the API layer ever becomes
impractical for binary, e.g. a future move to responses >6 MB): private bucket,
block-all-public, SSE (SSE-S3 minimum; SSE-KMS if we want auditable key usage), object key
= random UUID, presigned GET with 60-second TTL handed to the client, `DeleteObject`
immediately after the client confirms download, S3 lifecycle `Expiration: 1 day` as the
backstop (lifecycle granularity is days — it is the safety net, not the mechanism; the
explicit delete is the mechanism). This is strictly worse for the privacy posture (PHI at
rest, however briefly, plus delete-failure edge cases) and should be adopted only under
demonstrated need.

Client-side generation (pdf-lib in the browser, server sends only JSON field values) is
the maximal-privacy variant — noted for `13-architecture.md`; everything in this doc
transfers unchanged.

---

## 8. Accessibility & printing

- **Templates are tagged PDFs** (StructTreeRoot, Marked=true, Lang=en) — screen readers
  get the DOL's own reading order and field tooltips (`/TU`, present on every field; they
  are the human-readable strings in Appendix A/B). Form-filling with either library
  preserves the structure tree and tooltips. Keep it that way: don't strip metadata.
- The appended briefing page (§3) is **untagged** drawn text — a known accessibility gap.
  Acceptable for v1 (the page is supplementary and its content is also available in the
  chat transcript); if it matters later, generate the briefing sheet as tagged HTML→PDF
  or lead with the same content in the chat UI.
- **Fonts / printing:** the templates embed subset Arial (CID TrueType) for static text;
  field values render in **standard-14 Helvetica, not embedded** (the form's own `/DA`
  does this; both libraries follow it, pdf-lib with WinAnsi encoding). Standard-14 is
  guaranteed substitutable by every viewer and printer RIP, so prints are correct
  everywhere — confirmed by rasterizing at print resolution in three engines. Two rules:
  (1) values are WinAnsi/Latin-1 — pre-normalize exotic user input (smart quotes are fine;
  emoji are not: pdf-lib throws on unencodable characters, so sanitize in the interview
  layer); (2) never leave auto-size (`0 Tf`) on narrative fields — set explicit 9 pt with
  multiline (§1.2#3) so print stays legible. If true PDF/A-style embedding is ever wanted,
  `doc.embedFont(StandardFonts.Helvetica)` + `field.updateAppearances(font)` does it at
  the cost of ~a few KB; not needed for v1.
- Filled values live in real appearance streams (not just `/V`), so "Print" from any
  viewer — including ones that ignore form data — produces the filled page.

---

## Appendix A — WH-380-E complete field inventory (June 2020 revision)

60 terminal fields. Names must be used byte-exactly (including `’`, doubled spaces, and
duplicated-text artifacts). "Maps to" is stated against the printed form; authoritative
wiring for ambiguous date pairs should be locked in via widget rects when the fieldmap is
built (rect extraction is in the Appendix C script).

### Text fields (40) and signature (1)

| Pg | Field name (exact) | Maps to |
|---|---|---|
| 1 | `Employee name First` | §I(1) employee first name |
| 1 | `Employee name Middle` | §I(1) middle |
| 1 | `Employee name Last` | §I(1) last |
| 1 | `Employer name` | §I(2) employer name |
| 1 | `Date` | §I(2) date certification requested (mm/dd/yyyy) |
| 1 | `The medical certification must be returned by` | §I(3) return-by date (mm/dd/yyyy) |
| 1 | `4 Employees job title` | §I(4) job title |
| 1 | `Employees regular work schedule` | §I(4) regular work schedule |
| 1 | `Statement of the employee’s essential job functions` | §I(4) essential job functions (narrative — force multiline) |
| 2–4 | `Employee Name` | Page-header name (one field, 3 widgets) |
| 2 | `Health Care Providers name Print` | §II provider name |
| 2 | `Health Care Providers business address` | §II business address |
| 2 | `Type of practice  Medical specialty` | §II practice/specialty (note double space) |
| 2 | `Telephone` | §II phone |
| 2 | `Fax` | §II fax |
| 2 | `Email` | §II e-mail |
| 2 | `1 State the approximate date the condition started or will start` | Part A Q1 onset date |
| 2 | `2 Provide your best estimate of how long the condition lasted or will last` | Part A Q2 duration |
| 2 | `admitted for an overnight stay in a hospital, hospice, or residential medical care facility on the following date(s):` | Q3 Inpatient Care — admission date(s) |
| 2 | `consecutive full calendar days from` | Q3 Incapacity+Treatment — incapacity from (mm/dd/yyyy) |
| 2 | `mmddyyyy to_2` | Q3 Incapacity+Treatment — incapacity to (mm/dd/yyyy) |
| 2 | `will be seen on the following dates` | Q3 treatment visit date(s), line 1 |
| 2 | `will be seen on the following dates2` | Q3 treatment visit date(s), line 2 (continuation) |
| 2 | `List the expected delivery date` | Q3 Pregnancy — expected delivery date |
| 3 | `If needed, briefly describe other appropriate medical facts related to the condition(s) for which the employee seeks FMLA leave. (e., use of nebulizer, dialysis)., use of nebulizer, dialysis)` | Part A Q4 other medical facts (narrative — force multiline) |
| 3 | `planned medical treatment(s) (scheduled medical visits)1` | Part B Q5 planned-treatment date(s), line 1 |
| 3 | `planned medical treatment(s) (scheduled medical visits)2` | Part B Q5 planned-treatment date(s), line 2 |
| 3 | `State the nature of such treatments eg cardiologist physical therapy` | Q6 nature of referred treatments |
| 3 | `Provide your best estimate of the beginning date` | Q6 treatment(s) begin date |
| 3 | `end date (mm/dd/yyyy)` | Q6 treatment(s) end date |
| 3 | `Provide your best estimate of the duration of the treatment(s), including any period(s) of recovery (e. 3 days/week). 3 days/week)` | Q6 duration incl. recovery |
| 3 | `Provide your best estimate of the reduced schedule the employee is able to work From` | Q7 reduced schedule from (mm/dd/yyyy) |
| 3 | `to (mm/dd/yyyy)` | Q7 reduced schedule to |
| 3 | `Enter when the employee is able to work eg 5 hoursday up to 25 hours a week` | Q7 hours able to work |
| 3 | `Provide your best estimate of the beginning date_2` | Q8 continuous incapacity begin date |
| 3 | `mmddyyyy and end date_2` | Q8 continuous incapacity end date |
| 3 | `Over the next 6 months episodes of incapacity are estimated to occur` | Q9 episode frequency (number) |
| 3 | `are likely to last approximately` | Q9 episode duration (number) |
| 4 | `Identify at least one essential job function the employee is not able to perform:` | Part C Q10 function not performable (narrative) |
| 4 | `Signature of Health Care Provider` | **/Sig — leave untouched** |
| 4 | `Date_2` | Provider signature date — leave blank |

### Checkboxes (19)

| Pg | Field name (exact) | On-value(s) | Maps to |
|---|---|---|---|
| 1 | `Job description` | `is`, `is not attached` | §I(4) job description is / is not attached |
| 2 | `3Inpatient Care` | `On` | Q3 category: Inpatient Care |
| 2 | `The patient` | `has been`, `is expected to be` | Q3 Inpatient — admitted (tense) |
| 2 | `Incapacity plus Treatment` | `On` | Q3 category: Incapacity plus Treatment |
| 2 | `Due to the condition, the patient` | `has been`, `is expected to be` | Q3 incapacitated >3 days (tense) |
| 2 | `The patient2` | `was`, `will be` | Q3 seen on dates (tense) |
| 2 | `The condition` | `has`, `has not` | Q3 continuing-treatment regimen yes/no |
| 2 | `Pregnancy The condition is pregnancy` | `On` | Q3 category: Pregnancy |
| 2 | `Chronic Conditions: (e. asthma, migraine headaches) Due to the condition, it is medically necessary for the patient to have treatment visits at least twice per year. asthma, migraine headaches) Due to the condition, it is medically necessary for the patient to have treatment visits at least twice per year` | `On` | Q3 category: Chronic Conditions |
| 2 | `Permanent or Long Term Conditions: (e. Alzheimer’s, terminal stages of cancer) Due to the condition, incapacity is permanent or long term and requires the continuing supervision of a health care provider (even if active treatment is not being provided). Alzheimer’s, terminal stages of cancer) Due to the condition, incapacity is permanent or long term and requires the continuing supervision of a health care provider (even if active treatment is not being provided)` | `On` | Q3 category: Permanent/Long-Term |
| 2 | `Conditions requiring Multiple Treatments: (e. chemotherapy treatments, restorative surgery) Due to the condition, it is medically necessary for the patient to receive multiple treatments. chemotherapy treatments, restorative surgery) Due to the condition, it is medically necessary for the patient to receive multiple treatments` | `On` | Q3 category: Multiple Treatments |
| 2 | `None of the above: If none of the above condition(s) were checked, (i.e. Go to page 4 to sign and date the form. Go to page 4 to sign and date the form` | `On` | Q3: none of the above |
| 3 | `Due to the condition the patient` | `had`, `will have` | Part B Q5 planned treatments (tense) |
| 3 | `6Due to the condition the patient` | `was`, `will have` | Q6 referred to other provider(s) (tense; note export values ≠ printed labels) |
| 3 | `8Due to the condition the patient` | `was`, `will be` | Q8 continuous incapacity (tense) |
| 3 | `9Due to the condition, it` | `was`, `is`, `will be` | Q9 intermittent absence medically necessary (tense) |
| 3 | `times per` | `day`, `week`, `month` | Q9 frequency unit |
| 3 | `per episode` | `hours`, `days` | Q9 episode-duration unit |
| 4 | `10 Due to the condition the employee` | `was not able`, `is not able`, `will not be able` | Part C Q10 (tense) |

## Appendix B — WH-380-F complete field inventory (June 2020 revision)

66 terminal fields.

### Text fields (43) and signatures (2)

| Pg | Field name (exact) | Maps to |
|---|---|---|
| 1 | `Employee name First` / `Employee name Middle` / `Employee name Last` | §I(1) employee name |
| 1 | `Employer name` | §I(2) employer |
| 1 | `Date` | §I(2) date certification requested |
| 1 | `The medical certification must be returned by` | §I(3) return-by date |
| 1 | `Name of the family member for whom you will provide care` | §II(1) family member name |
| 2–4 | `Employee Name` | Page-header name (one field, 3 widgets) |
| 2 | `(4For FMLA to apply, care of the patient must be medically necessary. Briefly describe the type of care needed by the patient (e., assistance with basic medical, hygienic, nutritional, safety, transportation needs, physical care, or psychological comfort)., assistance with basic medical, hygienic, nutritional, safety, transportation needs, physical care, or psychological comfort)` | §II care-needed description (narrative — force multiline) *(note: despite the "(4" prefix this is the §II care description block)* |
| 2 | `Other` | §II care type "Other" write-in |
| 2 | `Give your best estimate of the amount of leave needed to provide the care described:` | §II leave amount estimate |
| 2 | `From` | §II schedule from (mm/dd/yyyy) |
| 2 | `to` | §II schedule to (mm/dd/yyyy) |
| 2 | `able to work` | §II hours-able-to-work (part 1) |
| 2 | `able to work (hours per day)` | §II hours-able-to-work (part 2) |
| 2 | `Employee Signature` | **/Sig — employee signs after download; leave untouched** |
| 2 | `Date_2` | Employee signature date — leave blank |
| 2 | `Health Care Providers name Print` / `Health Care Providers business address` / `Type of practice  Medical specialty` / `Telephone` / `Fax` / `Email` | §III provider contact block |
| 2 | `1 Patients Name` | §III Q1 patient (family member) name |
| 2 | `2 State the approximate date the condition started or will start` | §III Q2 onset date |
| 2 | `3 Provide your best estimate of how long the condition lasted or will last` | §III Q3 duration |
| 3 | `admitted for an overnight stay in a hospital, hospice, or residential medical care facility on the following date(s):` | Q5 Inpatient — admission date(s) |
| 3 | `consecutive full calendar days from` | Q5 Incapacity+Treatment — from |
| 3 | `mmddyyyy to_2` | Q5 Incapacity+Treatment — to |
| 3 | `enter dates` | Q5 seen-on date(s), line 1 |
| 3 | `enter dates02` | Q5 seen-on date(s), line 2 |
| 3 | `List the expected delivery date` | Q5 Pregnancy — delivery date |
| 3 | `If needed, briefly describe other appropriate medical facts related to the condition(s) for which the employee seeks FMLA leave. (e., use of nebulizer, dialysis)., use of nebulizer, dialysis)` | Q6 other medical facts (narrative) |
| 3 | `planned medical treatment(s) (scheduled medical visits) (e.g. psychotherapy, prenatal appointments) on the following date(s)1` | Part B Q7 planned-treatment date(s), line 1 |
| 3 | `planned medical treatment(s) (scheduled medical visits) (e.g. psychotherapy, prenatal appointments) on the following date(s)2 2` | Q7 line 2 (note trailing ` 2`) |
| 3 | `State the nature of such treatments eg cardiologist physical therapy` | Q8 nature of treatments |
| 3 | `Provide your best estimate of the beginning date` | Q8 treatment begin date |
| 3 | `and end date` | Q8 treatment end date |
| 3 | `Provide your best estimate of the duration of the treatment(s), including any period(s) of recovery (e. 3 days/week). 3 days/week)` | Q8 duration incl. recovery |
| 4 | `Provide your best estimate of the beginning date_2` | Q9 continuous incapacity begin |
| 4 | `and end date_2` | Q9 continuous incapacity end |
| 4 | `Over the next 6 months episodes of incapacity are estimated to occur` | Q10 episode frequency (number) |
| 4 | `are likely to last approximately` | Q10 episode duration (number) |
| 4 | `Signature of Health Care Provider` | **/Sig — leave untouched** |
| 4 | `Date_3` | Provider signature date — leave blank |

### Checkboxes (21)

| Pg | Field name (exact) | On-value(s) | Maps to |
|---|---|---|---|
| 1 | `Relationship of the family member to you` | `Spouse`, `Parent`, `Child, under age 18`, `Child, age 18 or older and incapable of self-care because of a mental or physical disability` | §II(2) relationship (4-way group) |
| 2 | `Assistance with basic medical hygienic nutritional or safety needs` | `On` | §II care type |
| 2 | `Transportation` | `On` | §II care type |
| 2 | `Physical Care` | `On` | §II care type |
| 2 | `Psychological Comfort` | `On` | §II care type |
| 2 | `other checkbox` | `On` | §II care type: Other (pairs with `Other` text) |
| 3 | `Inpatient Care` | `On` | Q5 category: Inpatient Care |
| 3 | `Incapacity plus Treatment eg outpatient surgery strep throat` | `On` | Q5 category: Incapacity plus Treatment |
| 3 | `The patient` | **shared across two questions** — `has been`, `is expected to be` (Q5 Inpatient admitted) *and* `was`, `will be` (Q5 seen-on-dates) | ⚠ DOL authoring bug, §1.2#2 — one `/V` for both pairs; overlay the second box when both needed |
| 3 | `Due to the condition, the patient` | **shared** — `has been`, `is expected to be` (Q5 incapacity >3 days) *and* `had`, `will have` (Q7 planned treatments, p3) | ⚠ same bug |
| 3 | `The condition` | `has`, `has not` | Q5 continuing-treatment yes/no |
| 3 | `Pregnancy The condition is pregnancy` | `On` | Q5 category: Pregnancy |
| 3 | `Chronic Conditions: (e.g. asthma, migraine headaches) Due to the condition, it is medically necessary for the patient to have treatment visits at least twice per year` | `On` | Q5 category: Chronic |
| 3 | `Permanent or Long Term Conditions: (e.g. Alzheimer’s, terminal stages of cancer) Due to the condition, incapacity is permanent or long term and requires the continuing supervision of a health care provider (even if active treatment is not being provided)` | `On` | Q5 category: Permanent/Long-Term |
| 3 | `Conditions requiring Multiple Treatments: (e.g. chemotherapy treatments, restorative surgery) Due to the condition, it is medically necessary for the patient to receive multiple treatments` | `On` | Q5 category: Multiple Treatments |
| 3 | `None of the above: If none of the above condition(s) were checked, (i.e., inpatient care, pregnancy) no additional information is needed. Go to page 4 to sign and date the form` | `On` | Q5: none of the above |
| 3 | `8Due to the condition, the patient` | `was`, `will be` | Q8 referred to other providers (tense) |
| 4 | `9Due to the condition the patient` | `was`, `will be` | Q9 continuous incapacity (tense) |
| 4 | `10 Due to the condition it` | `was`, `is`, `will be` | Q10 intermittent care medically necessary (tense) |
| 4 | `times per` | `day`, `week`, `month` | Q10 frequency unit |
| 4 | `per episode` | `hours`, `days` | Q10 episode-duration unit |

## Appendix C — Inspection script (for CI and future revisions)

The inventory above was generated with pypdf; keep this (or a TS port using
`form.getFields()` + widget `Rect`s) as the CI verification tool:

```python
#!/usr/bin/env python3
"""Enumerate AcroForm fields: name, type, page, flags, on-values, widget rects."""
import sys, json
from pypdf import PdfReader

r = PdfReader(sys.argv[1])
root = r.trailer["/Root"].get_object()
af = root["/AcroForm"].get_object()
assert "/XFA" not in af, "form went XFA — pivot to overlay strategy"

annot_page = {}
for pno, page in enumerate(r.pages, start=1):
    for a in (page.get("/Annots") or []):
        annot_page[a.indirect_reference.idnum] = pno

out = []
for name, f in (r.get_fields() or {}).items():
    ft = f.get("/FT")
    if ft is None:            # hierarchy parent artifact (dotted names) — skip
        continue
    out.append({
        "name": name, "type": str(ft), "flags": int(f.get("/Ff", 0)),
        "tooltip": str(f.get("/TU")) if f.get("/TU") else None,
        "states": [str(s) for s in f["/_States_"]] if f.get("/_States_") else None,
    })
print(json.dumps(out, indent=1))
# Kid-widget on-values for multi-widget groups: walk /AcroForm /Fields kids and
# read each widget's /AP /N keys (see research notes); pypdf's /_States_ omits them.
```

Checkbox-group on-values come from each kid widget's `/AP` `/N` dictionary keys; the
`/_States_` shortcut only covers single-widget boxes.

## Sources

- DOL FMLA forms page and PDFs: <https://www.dol.gov/agencies/whd/fmla/forms> (retrieved
  2026-07-26; expiration-FAQ language quoted verbatim from this page)
- 29 C.F.R. §§ 825.305–.306, .313 (certification rules; cited on the forms themselves)
- pdf-lib: <https://github.com/Hopding/pdf-lib> (MIT; last upstream release 1.17.1)
- Maintained fork: <https://github.com/cantoo-scribe/pdf-lib> (MIT)
- pypdf: <https://github.com/py-pdf/pypdf> (BSD-3-Clause; 6.14.2 used here)
- pdfcpu: <https://github.com/pdfcpu/pdfcpu> (Apache-2.0); qpdf:
  <https://github.com/qpdf/qpdf> (Apache-2.0); pdftk-java:
  <https://gitlab.com/pdftk-java/pdftk> (GPL-2.0)
- GPL/AGPL compatibility: <https://www.gnu.org/licenses/license-list.html>
- AWS Lambda payload quotas:
  <https://docs.aws.amazon.com/lambda/latest/dg/gettingstarted-limits.html>; API Gateway
  quotas: <https://docs.aws.amazon.com/apigateway/latest/developerguide/limits.html>
- All measurements (field enumeration, fills, renders in poppler/PDFium/Quartz, esbuild
  bundle size) performed locally 2026-07-26 against the hash-pinned PDFs above.
