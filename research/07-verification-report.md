# 07 — Adversarial Verification Report

**Verification date:** 2026-07-26.
**Scope:** research docs 01–06 (plus the field-count and form-revision claims in `eng/12-pdf-generation.md`).
**Mandate:** attempt to refute every high-impact claim against primary sources; fix errors in place; reconcile contradictions; mark what cannot be verified.

---

## 1. Methodology

All checks were run against primary sources retrieved independently during this pass (not the writing agents' captures, except where noted):

1. **Regulations.** Full XML of 29 CFR Part 825 and Part 1635 pulled fresh from the official eCFR versioner API (`/api/versioner/v1/full/2026-07-23/title-29.xml?part=825` and `?part=1635` — issue date 2026-07-23, the same text the docs cite), split into per-section plain text, and grepped/read for every numeric claim, quotation, and citation checked.
2. **Forms.** The four pinned PDFs in `research/forms/` (WH-380-E, WH-380-F, WH-381, WH-382) were opened directly: AcroForm field trees enumerated with pypdf 6.14.2 (terminal fields vs. hierarchy nodes, by type), and full page text extracted and searched for every exact-label claim in docs 02/03/04/06.
3. **DOL guidance.** The forms page was fetched from the Internet Archive's **2026-07-23 capture** (dol.gov blocks direct fetchers; the capture is three days old). Field Assistance Bulletin 2020-8 was retrieved as the actual DOL PDF via a 2026-03-09 Wayback capture and read in full. Fact-sheet claims were checked against the capture set in the session scratchpad (titles, revision dates, and every named example the docs cite), with the #28G/#28P/#28Q renumbering and #28L's continued existence independently confirmed via web search.
4. **OMB status.** reginfo.gov ICR history for control number 1235-0003 fetched directly.
5. **Cases and opinion letters.** *Hansen v. Fincantieri*, *Hansler v. Lehigh Valley*, FMLA2019-2-A, and FMLA2025-1-A verified by web search against court/DOL-hosted copies and multiple law-firm summaries.
6. **Negative claims** ("Section 7048" does not exist) verified by full-text search of the Part 825 XML, all four form PDFs, and web search.

Everything below is classified **CONFIRMED** (checks out against a primary source), **CORRECTED** (wrong; fixed in place), or **COULD-NOT-VERIFY** (left marked UNVERIFIED in the doc).

---

## 2. Resolution of the known issues (1a–1e)

### 1a. "Section 7048" — confirmed nonexistent; notes cleaned up
- The string "7048" appears **nowhere** in the current full text of 29 CFR Part 825, nor in the extracted text of WH-380-E, WH-380-F, WH-381, or WH-382. The FMLA statute occupies 29 U.S.C. §§ 2601–2654 (ch. 28); the forms themselves cite only 29 U.S.C. §§ 2613, 2614(c)(3), and 2616. Web search for "Section 7048" + FMLA surfaces no such provision.
- The real signature/date rules: an unsigned or undated certification is an "applicable entry not completed" → **incomplete** under 825.305(c) (written deficiency notice + 7-calendar-day cure); the employer's only signature-verification tool is **authentication** under 825.307(a) (confirm the provider completed/authorized the form; no additional medical information).
- **Fixed:** doc 02 §4 signature block and §8; doc 03 §5 signature row and §9 — the UNVERIFIED hedging replaced with the clean rule statement; the phantom reference retained only as a one-line historical note so future readers don't reintroduce it.

### 1b. Field counts — eng/12 was right; docs 02/03 were wrong
Ground truth from pypdf enumeration of the pinned PDFs (script rerun this pass):

| Form | Terminal (fillable) fields | By type | Hierarchy parent nodes (non-fillable) | Total tree nodes |
|---|---|---|---|---|
| WH-380-E | **60** | 40 text, 19 checkbox, 1 signature | 14 | 74 |
| WH-380-F | **66** | 43 text, 21 checkbox, 2 signatures | 19 | 85 |

- eng/12's counts (60/66 terminal) are **CONFIRMED exactly**, including the type breakdown.
- Docs 02/03 claimed "67-name" and "77-name" lists. Those numbers match *no* counting method (not terminal fields, not total tree nodes 74/85, not top-level `/Fields` arrays 60/65) — they were simply wrong.
- **Fixed:** docs 02 §7 and 03 §8 now state 60/66 terminal fields with the type breakdown, explain the hierarchy-parent artifact (Acrobat split names containing periods into parent/child nodes; only terminal fields accept values), and point to eng/12's appendices as the byte-exact inventory. eng/12 untouched.

### 1c. Estimates: "ceilings" vs. "not caps" — both docs now state the same two-sided rule
Both authorities verified:
- **825.308(c)(2)** (current eCFR text): a significant change in circumstances — its own example is migraine absences running 4 days when 1–2 were certified — permits recertification sooner than 30 days. 825.308(e) separately allows sending the absence record to the provider for a consistency check.
- ***Hansen v. Fincantieri Marine Grp., LLC*, 763 F.3d 832 (7th Cir. 2014)**: an employer may not summarily deny FMLA leave because absences exceed the certified estimate ("an estimate, by definition, is not exact and cannot be treated as a certain and precise schedule"); certified 4 episodes/6 months at 2–5 days, employee exceeded it, summary judgment for employer reversed.
- The complete rule: **exceeding an estimate triggers recertification rights, not automatic denial** — but the challenge is real and the employee bears the friction.
- **Fixed:** doc 05 §20 (was "estimates function as ceilings") and scenario 1(e) ("soft ceiling"), and doc 06 §2.2 and §4.4, all now state both sides with both authorities in matching language.

### 1d. Form-revision status — consistent everywhere now
Independently confirmed this pass: (i) the June 2020 revisions are still the forms served from dol.gov (forms page capture of **2026-07-23** still links WH-380-E/F, Español variants included; eng/12 verified byte-identical hashes on 2026-07-26); (ii) the printed OMB 1235-0003 expiration **6/30/2026 has passed**; (iii) the forms page carries the FAQ verbatim as quoted in docs 02 and eng/12 ("The expiration date of the DOL forms has passed, are they still effective? Yes. The content … is still applicable, regardless of the expiration date…"); (iv) reginfo.gov shows renewal ICR **202605-1235-003**, "Extension without change of a currently approved collection," **received by OMB 06/26/2026, no conclusion action — pending**.
- Docs 02, 03, and eng/12 already described this correctly. **Doc 06 §4.7 said the expiration was "imminent" — wrong as of the research date; fixed** to passed/still-effective/ICR-pending, cross-referenced to the other docs.

### 1e. Fact-sheet renumbering (March 2025 reorg) — citations are current; two example misattributions fixed
Verified from the captures: #28 (rev. Mar 2025); **#28G "Medical Certification under the FMLA" (Mar 2025)** — the medical-certification sheet, as the docs cite it; **#28P "Taking Leave from Work When You or Your Family Member Has a Serious Health Condition" (Mar 2025)**; **#28Q (birth/placement/bonding, Mar 2025)**; #28K (Mar 2025); #28B/#28C (Mar 2025); #28O (May 2022); #28F (Mar 2023); #28H (Jan 2024); #28I (Mar 2025). **#28L** (same-employer spouses, Jan 2024) still exists at `28l-fmla-spouse` — doc 05's citation is valid. All six docs use the post-reorg numbers.
Two example-attribution errors found and **fixed in doc 05**: the "Trey" bounced-certification example is in **#28G**, not #28F (scenario 13, three spots); the "Angelique" hospice example is in **#28K**, not #28P (scenario 15 sources).

---

## 3. Corrections made (every edit, with authority)

| # | Doc / location | Original claim | Corrected claim | Authority |
|---|---|---|---|---|
| 1 | 06 §1.6 | Sequence ends in "designation notice (WH-381)" | Designation notice is **WH-382**; WH-381 is the Notice of Eligibility & Rights and Responsibilities | Pinned WH-381.pdf (title page: "Notice of Eligibility & Rights and Responsibilities," 4 pp.) and WH-382.pdf (title: "Designation Notice," 2 pp.); 825.300(b)–(d) |
| 2 | 06 §4.5 | "[WH-381 designation notice]" | WH-382 designation notice (WH-381 noted as the eligibility/rights notice) | Same as #1 |
| 3 | 06 §1.11 | "the employer pays only for second/third opinions **and recertifications** it demands" | Recertifications are **at the employee's expense** unless the employer provides otherwise; employer pays only for second/third opinions | 825.308(f) ("at the employee's expense unless the employer provides otherwise"); 825.307(b)–(c); now consistent with doc 06 §3.2 and doc 04 §7 |
| 4 | 06 §4.7 | OMB expiration 6/30/2026 "imminent" | Expiration **has passed**; forms remain effective per DOL forms-page FAQ; renewal ICR 202605-1235-003 pending at OMB (received 06/26/2026) | Wayback capture of dol.gov/agencies/whd/fmla/forms (2026-07-23); reginfo.gov ICR history |
| 5 | 02 §7 | "Full **67**-name list extractable" | **60 fillable terminal fields** (40 text / 19 checkbox / 1 signature) + 14 non-fillable hierarchy parent nodes (74 tree nodes); inventory in eng/12 App. A | pypdf enumeration of pinned WH-380-E.pdf, rerun 2026-07-26 |
| 6 | 03 §8 | "Full **77**-name list extractable" | **66 fillable terminal fields** (43 text / 21 checkbox / 2 signatures) + 19 hierarchy parent nodes (85 tree nodes); inventory in eng/12 App. B | pypdf enumeration of pinned WH-380-F.pdf |
| 7 | 05 scenario 13 (×3) | "Trey" example attributed to Fact Sheet **#28F** | Trey is in Fact Sheet **#28G** (medical certification) | #28G capture contains the Trey example verbatim; #28F does not |
| 8 | 05 scenario 15 | "Angelique" example attributed to **#28P** | Angelique is in **#28K** (adult children) | #28K capture ("19-year-old daughter … hospice"); #28P does not contain it |
| 9 | 05 §20 | "estimates function as **ceilings**" | Two-sided rule: not a cap (*Hansen*) / but exceeding permits early recertification (825.308(c)(2)) and pattern check (825.308(e)) | 825.308(c)(2), (e) current text; *Hansen*, 763 F.3d 832 (7th Cir. 2014) |
| 10 | 05 scenario 1(e) | "certified numbers function as a soft ceiling" | Same two-sided rule, matching §20 and doc 06 | Same as #9 |
| 11 | 06 §2.2, §4.4 | "estimates … not caps" stated without the recertification flip side (§2.2) | Same two-sided rule, matching doc 05; full *Hansen* citation added | Same as #9 |
| 12 | 01 §5.5 | Employer "**must** request [certification] within 5 business days" | Employer "**should**" request within 5 business days; may request later only with reason to question appropriateness/duration | 825.305(b) verbatim ("the employer should request…") |
| 13 | 02 §4, §8 | "Section 7048" UNVERIFIED hedge note | Clean statement of the real rules (825.305(c) completeness; 825.307(a) authentication); nonexistence affirmatively verified | Full-text search of Part 825 XML + all four pinned PDFs + web search |
| 14 | 03 §5, §9 | Same | Same | Same |
| 15 | 01 §3.3, App. B | R&R "up to 15 days per event — UNVERIFIED" | Verified: 15 calendar days per instance of R&R leave | 825.126(b)(6)(ii) current text |
| 16 | 01 §4, App. B | FAB 2020-8 telemedicine criteria "UNVERIFIED" | Verified from the FAB itself (Dec. 29, 2020): examination/evaluation/treatment by a provider; permitted and accepted by state licensing authorities; generally by video conference; phone/letter/email/text insufficient by themselves | FAB 2020-8 PDF (DOL, via Wayback capture) |
| 17 | 03 §3, §9 | 825.122(k) "simple statement suffices" partly UNVERIFIED (truncated capture) | Verified in full: documentation "may take the form of a simple statement from the employee"; employee "is entitled to the return of the official document" | 825.122(k) current text |
| 18 | 04 verification notes | "WH-380-F was not separately inspected … UNVERIFIED" | F-form instruction text since verified page-by-page (doc 03 + this pass); note updated to cross-reference | Pinned WH-380-F.pdf text extraction |

No changes were needed to eng/12 (its two disputed claims — terminal field counts and the expiration status — were both confirmed correct).

---

## 4. Systematic spot-check

**Tally: 58 checks — 54 CONFIRMED, 4 CORRECTED (rows 1–12 above collapse into 4 distinct legal/factual claims: WH-381/382 mislabel, recert cost, field counts, one-sided estimates rule; the fact-sheet misattributions and "imminent" phrasing are counted inside their rows), 0 COULD-NOT-VERIFY among the spot-checked set.** Claims that remain unverifiable are catalogued in §6 — none of them were in the high-impact set.

### Confirmed against the eCFR current text (issue date 2026-07-23)

| # | Claim (as stated across the docs) | Cite | Result |
|---|---|---|---|
| 1 | Eligibility = 12 months + 1,250 hours in preceding 12 months + 50 employees within 75 miles | 825.110(a) | CONFIRMED |
| 2 | 12 months non-consecutive; 7-year break rule with USERRA/written-agreement exceptions; 52 weeks = 12 months | 825.110(b) | CONFIRMED |
| 3 | 1,250 hours = FLSA compensable hours worked (paid leave excluded); employer's burden absent records | 825.110(c) | CONFIRMED |
| 4 | Eligibility tested as of leave start; 50/75 headcount fixed when notice given | 825.110(d), (e) | CONFIRMED |
| 5 | Personal residence is not a worksite (telework); 75 **surface** miles, shortest route | 825.111(a)(2), (b) | CONFIRMED |
| 6 | Covered employer: 50+ employees in 20+ workweeks, current or preceding year; public agencies and schools regardless of size | 825.104(a) | CONFIRMED |
| 7 | Excluded-conditions list incl. "headaches other than migraine"; cosmetic-treatment exception; OTC/bed-rest not a regimen; routine physical/eye/dental exams not treatment | 825.113(c)–(d) | CONFIRMED |
| 8 | Inpatient care = overnight stay in hospital, **hospice**, or residential medical care facility + related incapacity/subsequent treatment | 825.114 | CONFIRMED |
| 9 | Incapacity+treatment: **more than 3 consecutive full calendar days**; 2 in-person visits within 30 days (first within 7 days) OR 1 visit within 7 days + regimen; provider (not employer) decides; extenuating-circumstances escape | 825.115(a)(1)–(5) | CONFIRMED |
| 10 | Pregnancy/prenatal: any incapacity; chronic: ≥2 visits/year + extended period + episodic (asthma, diabetes, epilepsy) | 825.115(b), (c) | CONFIRMED |
| 11 | Permanent/long-term (Alzheimer's, severe stroke, terminal stages); multiple treatments (restorative surgery; cancer/chemo, severe arthritis/PT, kidney disease/dialysis) | 825.115(d), (e) | CONFIRMED |
| 12 | 825.115(f): pregnancy/chronic absences qualify with no treatment that day and under 3 days — asthma attack, pollen-count, morning-sickness examples | 825.115(f) | CONFIRMED (verbatim) |
| 13 | Bonding expires 12 months after birth; same-employer spouses combined 12 weeks for birth/placement/parent-care **only**; each parent gets a full 12 weeks for a newborn with a serious health condition | 825.120(a)(2), (3), (6) | CONFIRMED |
| 14 | Bonding intermittent leave needs employer agreement; agreement **not** required for SHC of expectant mother or newborn | 825.120(b) last sentence; 825.202(c) | CONFIRMED |
| 15 | Spouse = place-of-celebration incl. same-sex/common-law; parent excludes parents-in-law; adult child = 18+ AND incapable of self-care (3+ ADLs/IADLs) due to ADA disability | 825.122(b), (c), (d) | CONFIRMED |
| 16 | Relationship documentation: simple employee statement suffices; official documents must be returned | 825.122(k) | CONFIRMED (upgraded from UNVERIFIED) |
| 17 | Unable to perform = cannot work at all OR any one essential function; treatment absence auto-qualifies; employer *option* to supply functions statement; sufficient cert must specify functions; functions frozen at notice/leave start | 825.123(a)–(b) | CONFIRMED |
| 18 | "Needed to care" = physical + psychological care; psych comfort for patient on inpatient/home care; substituting for other caregivers; arranging changes in care (nursing-home transfer); need NOT be the only available caregiver; shared/intermittent care counts | 825.124(a)–(c) | CONFIRMED |
| 19 | Provider roster: MD/DO; podiatrist/dentist/clinical psychologist/optometrist; chiropractor **only** for manual spine manipulation of X-ray-demonstrated subluxation; NP/nurse-midwife/CSW/PA; Christian Science practitioners (examination-not-treatment rule for 2nd/3rd opinions); plan-accepted providers; foreign providers | 825.125 | CONFIRMED |
| 20 | Exigency R&R = 15 calendar days per instance | 825.126(b)(6)(ii) | CONFIRMED (upgraded) |
| 21 | Military caregiver: 26 workweeks in a single 12-month period; combined cap with 12-week sub-cap for other reasons; unused caregiver leave forfeited | 825.127(e) | CONFIRMED |
| 22 | Four 12-month methods; stacking 12+12 across fixed-year boundary; rolling = "fall in and out"; uncommitted employer → most-beneficial method; 60-day notice to change; holiday/shutdown counting | 825.200(b)–(e), (h) | CONFIRMED |
| 23 | Intermittent = separate blocks, "an hour or more to several weeks"; medical-necessity requirement; chemo/prenatal/morning-sickness examples in the reg | 825.202(a)–(b) | CONFIRMED |
| 24 | Reasonable-effort scheduling of planned treatment; temporary transfer with equivalent pay/benefits; anti-discouragement transfer limits | 825.203; 825.204(a)–(d) | CONFIRMED |
| 25 | Increments: no greater than shortest used for other leave, never > 1 hour; smallest across leave types; never charged while working; physical-impossibility exception | 825.205(a) | CONFIRMED |
| 26 | Entitlement math: actual workweek is the unit; 8/40 = 1/5; half-days = 1/2; 10/30 = 1/3; hourly conversion allowed; variable schedules → 12-month weekly average; required OT counts (8/48 = 1/6), voluntary OT never | 825.205(b)–(c) | CONFIRMED (all four fractions verbatim; 600-hour example verified to FS #28I) |
| 27 | Substitution: employee may elect / employer may require; disability-plan/workers-comp pay = "not unpaid," no forced substitution; light-duty offer may be declined, unpaid FMLA continues | 825.207(a), (d)–(e); 825.220(d) | CONFIRMED |
| 28 | Failure to return after leave: employer premium recovery barred if non-return due to the condition; 30 calendar days back = "returned" | 825.213(a), (c) | CONFIRMED |
| 29 | Key employee: salaried + highest-paid 10% (salaried and non-salaried) within 75 miles, determined at leave notice; "substantial and grievous economic injury" > ADA undue hardship | 825.217; 825.218(d) | CONFIRMED |
| 30 | Interference incl. discouraging leave and counting FMLA under **no-fault attendance policies**; negative-factor prohibition | 825.220(b)–(c) | CONFIRMED |
| 31 | Posting CMP "not to exceed **$216** for each separate offense" in the current text; poster = WHD Publication 1420 | 825.300(a) | CONFIRMED (current eCFR text as of 2026-07-23) |
| 32 | Eligibility notice within 5 business days + at least one reason if ineligible; eligibility per reason holds all leave year; written R&R notice; designation notice within 5 business days of enough information; usage reporting on request max once per 30 days (pay-stub OK) | 825.300(b)–(d) | CONFIRMED |
| 33 | Retroactive designation with notice where no harm; remedies require harm | 825.301(d)–(e) | CONFIRMED |
| 34 | Employee notice: 30 days foreseeable / ASAP (same or next business day); usual call-in procedures; "calling in sick" insufficient; previously-certified reason must be referenced ("reference either the qualifying reason for leave or the need for FMLA leave") | 825.302(a)–(d); 825.303(b)–(c) | CONFIRMED |
| 35 | Notice-failure consequences: delay up to 30 days after notice given (foreseeable-30-day case) | 825.304(b) | CONFIRMED |
| 36 | Certification request: written notice each time (oral OK for subsequent); "should" request within 5 business days; 15 calendar days to return + diligent-good-faith extension | 825.305(a)–(b) | CONFIRMED (doc 01's "must" corrected to "should") |
| 37 | Incomplete = applicable entries not completed; insufficient = vague/ambiguous/non-responsive; written deficiency statement + 7 calendar days to cure; **unreturned cert = failure to provide, no cure right** | 825.305(c) | CONFIRMED (verbatim) |
| 38 | Annual new certification each leave year for multi-year conditions; subject to authentication/clarification **including second and third opinions** | 825.305(e) | CONFIRMED |
| 39 | Certification content items (a)(1)–(8) exactly as mapped to the form fields in docs 01/02/03; optional forms; "no information may be required beyond §§ 825.306–.308"; condition-scoped; release/waiver may not be required | 825.306(a), (b), (e) | CONFIRMED (full section read) |
| 40 | Diagnosis optional (medical facts "may include … diagnosis"; form: "may, but are not required to"; 28G: same) | 825.306(a)(3); form p.1; FS #28G | CONFIRMED |
| 41 | Authentication vs. clarification definitions; contact only via provider/HR/leave admin/management official; "under no circumstances" the direct supervisor; HIPAA authorization needed but cannot be compelled; unclear-and-unclarified cert may be denied | 825.307(a); 825.306(e) | CONFIRMED |
| 42 | Second opinion at employer expense, provider not regularly employed/contracted (limited-access exception); provisional entitlement pending; third opinion jointly selected, final and binding; bad-faith party bound by the other certification; copies within 5 business days; travel reimbursed; foreign certs accepted with translation | 825.307(b)–(f) | CONFIRMED |
| 43 | Recertification: ≥30-day floor, only with an absence; wait out certified minimum duration >30 days; **every 6 months with an absence in all cases (incl. "lifetime condition")**; early only for extension request / significant change (migraine example) / doubt (softball example); ≥15 calendar days to return; **employee's expense**; absence-pattern consistency question allowed; **no second/third opinions on recertification** | 825.308(a)–(f) | CONFIRMED (all subparts verbatim) |
| 44 | Fitness-for-duty: uniformly-applied policy; condition-specific; essential-functions version only if designation notice said so with functions list; no delay of restoration while clarifying; no 2nd/3rd opinions; employee cost; intermittent max once per 30 days with reasonable safety concerns; termination possible if neither FFD nor new cert at leave end | 825.312(a)–(f); 825.313(d) | CONFIRMED |
| 45 | Failure-to-provide timing: days 1–15 protected; denial from day 16 until sufficient cert arrives; day-45 example (30-day denial window); never provided → not FMLA leave | 825.313(a)–(c); FS #28G LaDonna/Denise examples | CONFIRMED |
| 46 | Substance abuse: leave only for treatment, not absence-because-of-use; family-member treatment care covered | 825.119 | CONFIRMED |
| 47 | GINA safe-harbor paragraph quoted **verbatim**; FMLA certification exception for family medical history; WH-380-E Part A GINA instruction printed on the form | 29 CFR 1635.8(b)(1)(i)(B), (b)(3); pinned PDF | CONFIRMED |
| 48 | Telemedicine parity criteria + audio-only insufficiency | FAB 2020-8 (Dec. 29, 2020), primary PDF | CONFIRMED (upgraded) |

### Confirmed against the pinned forms and DOL sources

| # | Claim | Result |
|---|---|---|
| 49 | Both forms: 4 pages, "Revised June 2020," OMB 1235-0003 / expires 6/30/2026, do-not-send banners top and bottom, PRA 3-year retention, ~15-min burden | CONFIRMED |
| 50 | Every exact-label claim tested in docs 02/03: "Either the employee or the employer may complete Section I"; "(List date certification requested)"; "Must allow at least 15 calendar days…"; "is / is not attached"; essential-functions frozen note ("whichever is earlier"); bonding-certification prohibition; "may not ask … more information than allowed"; Part B "lifetime/unknown/indeterminate" warning; "best estimate" (×8 on E); diagnosis-optional sentence; "None of the above … Go to page 4 to sign and date the form"; Part C auto-unable instruction; "Identify at least one essential job function"; the 6-month episode sentence; GINA instruction; incapacity definition | CONFIRMED (text extraction of pinned PDFs) |
| 51 | Structural asymmetry: WH-380-E has **no employee section and 1 signature** (provider); WH-380-F has employee Section II **with signature** (2 signatures total), relationship checkboxes incl. the 18+/incapable-of-self-care option, care-type checkboxes mirroring 825.124, the verbatim spouse/in-loco-parentis definition paragraph, employee-only reduced-schedule item II(5), provider Part A(4) care-needed question, and the word "essential" appearing **nowhere** on the F form | CONFIRMED (field inventory + text search) |
| 52 | WH-381 = "Notice of Eligibility & Rights and Responsibilities," 4 pp., with "certification form is attached / not attached" checkbox; WH-382 = "Designation Notice," 2 pp. | CONFIRMED (doc 06's two contrary references CORRECTED) |
| 53 | Forms page (capture 2026-07-23): still-effective FAQ verbatim; June 2020 forms still served; Español variants; five certification forms | CONFIRMED |
| 54 | OMB ICR 202605-1235-003 received 06/26/2026, extension without change, pending | CONFIRMED (reginfo.gov) |
| 55 | Fact-sheet numbering/dates: #28 Mar 2025, #28G Mar 2025 (medical certification), #28P Mar 2025 (SHC), #28Q Mar 2025, #28K Mar 2025, #28B/#28C Mar 2025, #28O May 2022, #28F Mar 2023, #28H Jan 2024, #28I Mar 2025, #28L exists (Jan 2024); airline crew 72/156 days in #28I; 600-hour conversion in #28I | CONFIRMED |
| 56 | Named examples: LaDonna, Denise, Xochitl (28G); Tony, Mira, Ramona, Xavier, Nia, Naomi, Matt, Maurice, Ghalen (28P); Qiang NICU (28Q, verbatim); Rajinder migraine, Shaye (28F); Karen, Anastasia/Alex (28O); Wesley, Isaac, Angelique, disability-at-any-age (28K); Sheila/Kayden (28) | CONFIRMED — except Trey (#28G, not #28F) and Angelique (#28K, not #28P), CORRECTED in doc 05 |
| 57 | Cases/letters: *Hansen*, 763 F.3d 832 (7th Cir. 2014) — no summary denial for exceeding estimates; *Hansler*, 798 F.3d 149 (3d Cir. 2015) — denial without cure opportunity reversed ("two days a week for approximately one month" cert); FMLA2019-2-A (Aug. 8, 2019, IEP/CSE meetings = arranging care, citing Wegelin/Ballard); FMLA2025-1-A (Jan. 14, 2025, no forced PTO substitution during state PFML benefits) | CONFIRMED |
| 58 | "Section 7048" does not exist in the FMLA statute, Part 825, or on any form | CONFIRMED (negative claim; see §2.1a) |

---

## 5. Cross-doc consistency sweep

- **Deadlines:** every occurrence of the core clocks was swept across all seven files — 15 **calendar** days (return), 7 **calendar** days (cure), 5 **business** days (employer notices/request), 30-day/6-month recertification, 30-day foreseeable employee notice. No unit inconsistencies remain.
- **Form-structure facts:** docs 02/03/05/06 agree (E: two sections, no employee signature; F: three sections, employee Section II + signature; reduced schedule on F lives only in II(5); Part C only on E). Verified against the PDFs.
- **WH-381/WH-382 roles:** now consistent everywhere (doc 06 was the outlier; fixed).
- **Field counts:** now consistent (60/66 terminal in 02, 03, and eng/12, with the hierarchy-node explanation).
- **Revision status:** now consistent (02, 03, 06, eng/12): expiration passed, forms effective, ICR pending.
- **Estimates rule:** now stated identically (two-sided) in 05 §20, 05 scenario 1, 06 §2.2, 06 §4.4.
- **Certification-cost rule:** now consistent (employee pays initial + recertifications; employer pays 2nd/3rd opinions) across 02 §5.6, 04 §§7–8, 06 §1.11/§3.2, 05 §19.
- **Glossary (doc 01) vs. usage:** terms (incapacity, regimen, chronic condition, increment, cure period, recertification, designation notice, in loco parentis, needed-to-care) are used consistently in 02–06; no conflicts found.
- **Telehealth:** doc 01 (now verified criteria) matches doc 06 §2.12 and doc 05 §0.1.

---

## 6. Remaining UNVERIFIED items and risk assessment

Items still marked UNVERIFIED in the docs, with an honest assessment of user harm if wrong:

| Item (doc) | Risk if wrong | Assessment |
|---|---|---|
| "Write N/A on inapplicable items" as best practice, not DOL instruction (02 §5.4, 03 §6.8, 06 §4.2) | **Low** | Correctly framed as practitioner practice; the legal rule (blank applicable entry = incomplete) is verified. |
| State paid-leave program roster; state mini-FMLA breadth (01 §9, 05 passim) | **Medium** | Docs only say "check your state" — safe posture. Would become high-risk only if the tool asserted specific state rules; it must not until a dedicated state-programs doc exists. |
| PWFA specifics (01 §9, 05 scenario 2) | **Medium** | Flag-only posture is correct; pregnant users may have accommodation rights beyond FMLA, and the docs say to point at EEOC guidance rather than assert content. |
| Clinical ballparks: prenatal visit cadence, chemo cycles, knee/stroke recovery, dialysis schedules, hospice 6-month prognosis (05, marked inline) | **Low–Medium** | The doc's own disclaimer forbids presenting these as fact; they are expectation-setting only. The provider certifies real numbers. This guardrail must survive into the system prompt. |
| State post-seizure driving rules (05 scenario 7) | **Low** | Flagged to the Epilepsy Foundation database; no rule asserted. |
| LPC/LMFT/PT provider-type gray zone (06 §2.10) | **Medium** | Framed as "risk, route through an in-scope provider" — the conservative and correct posture. If stated as a hard rule either way it could harm users; it is not. |
| Later-certification supersession of an earlier one (06 §2.8, DMEC practitioner consensus) | **Medium** | Marked as practitioner consensus, not a bright-line rule — correct. Worth a case-law pass before the agent warns users in strong terms. |
| Administrator's Interpretation 2013-1 full text (05 scenario 16) | **Low** | Its operative holdings (disability at any age; separate analyses) are independently verified via #28K, which is DOL's own current statement. |
| Barnes & Thornburg article content (06 §2.1) | **Nil** | Decorative citation; the underlying rule is verified from 825.305(c) and *Hansler*. |
| FS #77B / FAB 2022-2 contents (04 §10) | **Low** | Cited only as "referenced by 28G"; retaliation rule itself verified at 825.220. |
| Trackable-delivery/keep-copies advice as law (04 §12.5, 06 §1.4) | **Nil** | Explicitly marked practice guidance, not law. |
| Same-day vs. inpatient joint-replacement rates (05 scenario 5) | **Nil** | Marked; irrelevant to the legal analysis (the categories cover both paths). |

**Nothing in the UNVERIFIED set is a load-bearing legal rule.** Every deadline, threshold, definition, and process rule a chat agent would state to a user traces to a verified primary source.

Two forward-looking risks worth engineering attention rather than more research:
1. **Form re-issue.** When OMB concludes ICR 202605-1235-003, DOL will likely repost the forms with a new expiration date (possibly with regenerated field internals, as the 2024 silent touch showed). eng/12 §5's hash-pinning + CI inventory check is the right mitigation and should be implemented before launch.
2. **Regulatory drift.** The eCFR text verified here is the 2026-07-23 issue. The $216 posting penalty in particular is inflation-adjusted annually; treat any hard-coded dollar figure as having a shelf life.

---

## 7. Overall confidence statement

**Verdict: the six documents are fit for use as the knowledge base of a user-facing chat agent, with high confidence.**

The corpus survived a genuinely adversarial pass well. Of 58 high-impact checks, 54 were confirmed against primary sources — most verbatim. The four substantive errors found (WH-381/WH-382 designation-notice mislabel, recertification-cost misstatement, fabricated field counts, and the one-sided "estimates are ceilings" framing) were all real but none was catastrophic, and all are now fixed in place. The two fact-sheet example misattributions and the "expiration imminent" staleness were cosmetic. Notably, the errors clustered in doc 06 (the most secondary-source-driven doc) and in the field-count claims of docs 02/03 (numbers that appear to have been asserted rather than measured) — while doc 04, the process doc, and the regulatory analysis in docs 01 and 05 came through without a single substantive miss, and eng/12's hands-on measurements were exactly right.

Caveats to carry into the product: (1) the UNVERIFIED items in §6 must keep their hedged framing in any system prompt; (2) clinical numbers are illustrative only, per doc 05's disclaimer; (3) re-verify the forms and the penalty figure on the OMB renewal and each annual inflation adjustment; (4) state law and PWFA are flag-and-refer territory until separately researched. Within those bounds, a chat agent answering from these documents will be stating the law as it actually reads.
