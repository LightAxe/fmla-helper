# FMLA Overview: The Law, Eligibility, and the Leave Types

**Project:** fmla-helper — guided chat for completing FMLA medical certification forms WH-380-E (employee's own serious health condition) and WH-380-F (family member's serious health condition).

**Audience:** (1) developers building the product; (2) future AI system prompts. Written in plain language with the legal citation in parentheses. Every substantive claim is cited.

**Research date:** 2026-07-26. Regulatory text is from the **current eCFR text of 29 CFR Part 825, up to date as of 2026-07-23** (retrieved via the official eCFR API). DOL fact sheets were retrieved from dol.gov (Fact Sheet #28) and from June 2026 Internet Archive captures of dol.gov (the others); revision dates are noted per sheet. Statute section numbering verified against the Office of the Law Revision Counsel (uscode.house.gov).

**Primary sources:**
- Statute: Family and Medical Leave Act of 1993, 29 U.S.C. ch. 28 (§ 2601 et seq.). Key sections: § 2601 (findings/purposes), § 2611 (definitions), § 2612 (leave requirement), § 2613 (certification), § 2614 (employment and benefits protection), § 2615 (prohibited acts), § 2617 (enforcement), § 2619 (notice).
- Regulations: 29 CFR Part 825 ("The Family and Medical Leave Act of 1993"), administered by the DOL Wage and Hour Division (WHD). Authority: 29 U.S.C. 2654.
- DOL WHD guidance: https://www.dol.gov/agencies/whd/fmla ; Fact Sheet #28 series; *The Employee's Guide to the Family and Medical Leave Act* (https://www.dol.gov/sites/dolgov/files/WHD/legacy/files/employeeguide.pdf) and *The Employer's Guide to the Family and Medical Leave Act* (https://www.dol.gov/sites/dolgov/files/WHD/legacy/files/employerguide.pdf) — both URLs verified live via January 2026 archive captures.
- Key fact sheets used here: #28 (FMLA overview, rev. March 2025), #28F (qualifying reasons), #28G (medical certification, rev. March 2025), #28H (12-month period, rev. January 2024), #28I (counting leave use, rev. March 2025), #28P (serious health condition, rev. March 2025), forms page (https://www.dol.gov/agencies/whd/fmla/forms).

> **Caveat for the chat agent:** DOL fact sheets state that they "do not have the force and effect of law." The statute and 29 CFR Part 825 control. When precision matters, cite the CFR.

---

## 1. What the FMLA provides

The FMLA entitles **eligible employees** of **covered employers** to take **unpaid, job-protected leave** for specified family and medical reasons, with **continuation of group health insurance** under the same conditions as if the employee had not taken leave (29 U.S.C. 2612, 2614; Fact Sheet #28).

The core entitlement:

- **12 workweeks of leave in a 12-month period** for any one or more of the qualifying reasons (birth/bonding, adoption/foster placement, care of a spouse/son/daughter/parent with a serious health condition, the employee's own serious health condition, qualifying military exigency) (29 CFR 825.200(a)).
- **26 workweeks during a "single 12-month period"** for **military caregiver leave** — care for a covered servicemember or covered veteran with a serious injury or illness (29 CFR 825.200(f), 825.127(e)). During that single 12-month period, all FMLA leave combined is capped at 26 workweeks, with the non-military-caregiver reasons still capped at 12 (29 CFR 825.200(g), 825.127(e)(3)). **Military caregiver leave is out of scope for fmla-helper v1** (it uses forms WH-385/WH-385-V, not WH-380-E/F), but the tool should recognize it and mention the 26-week entitlement exists.
- **Unpaid** — but accrued employer-provided paid leave may run concurrently, by employee election or employer requirement (29 CFR 825.207(a); see § 8 below).
- **Job-protected** — on return, the employee must be restored to the same position or an equivalent position with equivalent pay, benefits, and terms and conditions (29 CFR 825.214, 825.215).
- **Benefits continuation** — the employer must maintain group health plan coverage during FMLA leave on the same conditions as if the employee had worked continuously (29 CFR 825.209(a)).
- **Anti-interference/anti-retaliation** — employers may not interfere with, restrain, or deny FMLA rights, may not use FMLA leave as a negative factor in employment actions, and may not count FMLA absences under no-fault attendance policies (29 CFR 825.220(a)–(c)).

Enforcement is by WHD complaint or private lawsuit (29 U.S.C. 2617; Fact Sheet #28). Most federal employees are covered by parallel Title II provisions administered by OPM, not by WHD (Fact Sheet #28) — the tool should flag federal employees as a special case.

---

## 2. Employee eligibility

An **eligible employee** works for a covered employer and meets all three of these tests (29 CFR 825.110(a)):

1. **Employed by this employer at least 12 months** (29 CFR 825.110(a)(1)).
2. **At least 1,250 hours of service during the 12 months immediately before the leave starts** (29 CFR 825.110(a)(2)).
3. **Works at a worksite where the employer has 50 or more employees within 75 miles** (29 CFR 825.110(a)(3)).

### 2.1 The 12-month test (need not be consecutive; 7-year rule)

- The 12 months **need not be consecutive** (29 CFR 825.110(b)).
- **7-year rule:** employment before a break in service of **seven years or more** generally does *not* have to be counted — but it **must** be counted when (i) the break was due to USERRA-covered military service (and the service period itself counts toward the 12 months), or (ii) a written agreement (including a CBA) reflected the employer's intention to rehire (e.g., breaks for education or childrearing) (29 CFR 825.110(b)(1)–(2)). Employers *may* voluntarily count pre-break employment beyond 7 years if they do so uniformly (29 CFR 825.110(b)(4)).
- Any week the employee is **on the payroll for any part of the week** (including paid or unpaid leave during which benefits are provided) counts as a week of employment; **52 weeks = 12 months** for intermittent/occasional/casual employment (29 CFR 825.110(b)(3)).

### 2.2 The 1,250-hours test

- Counted under **FLSA principles for compensable hours actually worked** (29 CFR 825.110(c)(1), citing 29 CFR part 785). Paid vacation, sick leave, and other non-working paid time do **not** count as hours of service, because the test is hours *worked* under the FLSA (29 CFR 825.110(c)(1) — "the determining factor is the number of hours an employee has worked").
- **USERRA credit:** returning servicemembers are credited with the hours they *would have* worked during military service (29 CFR 825.110(c)(2); 825.702(g)).
- **Burden on the employer:** if the employer kept no accurate hours records (e.g., FLSA-exempt employees, teachers), the **employer** bears the burden of showing the employee did *not* work 1,250 hours (29 CFR 825.110(c)(3)).
- **Airline flight crews** have a special hours-of-service rule (29 CFR 825.110(a)(2), 825.801) and a days-based entitlement (72 days/156 days; Fact Sheet #28I) — out of scope for v1; flag as a special case.
- **Timing:** the 12-month and 1,250-hour tests are applied **as of the date the leave is to start** (29 CFR 825.110(d)). An employee can become eligible while already out on non-FMLA leave; the portion of leave after eligibility is met can be FMLA leave (29 CFR 825.110(d)).

### 2.3 The 50-employees-within-75-miles test

- Determined **when the employee gives notice of the need for leave**; once eligible for that notice of leave, later headcount drops do not revoke eligibility for that leave (29 CFR 825.110(e)).
- **Worksite:** ordinarily the site the employee reports to or from which work is assigned. A campus or contiguous group of locations can be one worksite (29 CFR 825.111(a)).
- **Remote/no-fixed-site employees:** an employee's **personal residence is not a worksite**. For teleworkers, salespeople, construction and transportation workers, the worksite is the office/home base **to which they report or from which assignments are made** (29 CFR 825.111(a)(2)). Practical effect: a fully remote employee is eligible if the office their work is assigned from has 50+ employees within 75 miles of *that office*.
- **75 miles** is measured in **surface miles** over public roads/waterways by the shortest route (29 CFR 825.111(b)).
- Headcount is based on **employees maintained on the payroll** — part-timers and employees on leave count (29 CFR 825.111(c), 825.105).

### 2.4 Covered employers

- **Private employers:** engaged in commerce and employing **50 or more employees for each working day during each of 20 or more calendar workweeks in the current or preceding calendar year** (29 CFR 825.104(a)).
- **Public agencies** (federal, state, local): covered **regardless of size** (29 CFR 825.104(a)).
- **Public and private elementary and secondary schools:** covered **regardless of size** (29 CFR 825.104(a)). (Note: employees of small schools still must individually satisfy the 50-within-75-miles *eligibility* test; coverage of the employer and eligibility of the employee are separate questions — 29 CFR 825.104(a) vs. 825.110(a)(3).)
- Separate corporate entities may be combined under the **integrated employer** test (common management, interrelated operations, centralized labor relations, common ownership) (29 CFR 825.104(c)(2)) or analyzed as **joint employers** (29 CFR 825.106). If integrated, all entities' employees count for coverage and eligibility (29 CFR 825.104(c)(2)).
- Employers may not manipulate structure or transfer employees to keep worksites under 50, change essential job functions to block leave, or cut hours to defeat eligibility — that is unlawful interference (29 CFR 825.220(b)).

### 2.5 Common eligibility misconceptions (for the chat agent to correct)

Each of these follows from the citations above:

1. **"I'm part-time, so I don't qualify."** False as stated. There is no minimum weekly schedule; the test is 1,250 hours in the preceding 12 months (~24 hours/week averaged over a full year) (29 CFR 825.110(a)(2)).
2. **"My 12 months must be unbroken."** No — non-consecutive service counts, subject to the 7-year rule (29 CFR 825.110(b)).
3. **"My office has fewer than 50 people, so I'm out."** Maybe not — the count aggregates all of the employer's employees within 75 surface miles of the worksite, across locations (29 CFR 825.110(a)(3), 825.111).
4. **"I work from home, so my home is my worksite."** No — the worksite is the office the employee reports to or gets assignments from (29 CFR 825.111(a)(2)). This can cut either way and surprises remote workers.
5. **"My employer is covered, so I'm eligible."** Employer coverage (825.104) and employee eligibility (825.110) are separate tests; both must be met.
6. **"FMLA is paid leave."** FMLA itself is unpaid; pay comes only from concurrent employer paid leave, disability benefits, workers' comp, or a state paid-leave program (29 CFR 825.207; Fact Sheet #28).
7. **"You have to say the word 'FMLA' to be protected."** For a first leave request, no — the employee just has to give enough information to suggest an FMLA-qualifying reason (29 CFR 825.302(c), 825.303(b)).
8. **"Paid vacation/sick time I used counts toward my 1,250 hours."** Only hours actually worked count under FLSA principles (29 CFR 825.110(c)(1)).
9. **"My spouse and I each get 12 weeks for our new baby at the same company."** Spouses employed by the same employer may be limited to a **combined** 12 weeks for birth/bonding, placement, and care of a parent (29 CFR 825.120(a)(3), 825.121(a)(3)). Each retains the remainder of their individual 12 weeks for other reasons (e.g., own serious health condition).
10. **"Once eligible, always eligible."** Eligibility is determined per qualifying reason at the first instance of leave for that reason in the applicable 12-month period and holds for that reason for that period; it is re-tested for new leave reasons or a new leave year (29 CFR 825.300(b)(1), 825.110(d)–(e)).

---

## 3. Qualifying reasons for leave

Covered employers must grant leave to eligible employees (29 CFR 825.112(a)):

1. **Birth of a son or daughter and to care for the newborn** (29 CFR 825.112(a)(1), 825.120).
2. **Placement of a son or daughter for adoption or foster care** (29 CFR 825.112(a)(2), 825.121).
3. **To care for the employee's spouse, son, daughter, or parent with a serious health condition** (29 CFR 825.112(a)(3)). → **Form WH-380-F territory. Core use case.**
4. **The employee's own serious health condition that makes the employee unable to perform the functions of the job** (29 CFR 825.112(a)(4)). → **Form WH-380-E territory. Core use case.**
5. **Qualifying exigency** arising from the foreign deployment of the employee's spouse, son, daughter, or parent (29 CFR 825.112(a)(5), 825.126).
6. **Military caregiver leave** for a covered servicemember/veteran (29 CFR 825.112(a)(6), 825.127). Out of scope for v1.

Leave rights apply **equally to men and women**; fathers and mothers alike get birth/placement leave (29 CFR 825.112(b)).

### 3.1 The two core reasons for this product

**(a) Employee's own serious health condition (825.112(a)(4)).** "Unable to perform the functions of the position" means the health care provider finds the employee unable to work at all **or unable to perform any one essential function** of the position (ADA meaning, 29 CFR 1630.2(n)); an employee absent to *receive treatment* for a serious health condition is deemed unable to perform the job's essential functions during the absence (29 CFR 825.123(a)). The certification (WH-380-E) must contain information sufficient to establish the inability plus the medical facts, timing, and — for intermittent/reduced schedule — frequency/duration estimates (29 CFR 825.306(a); see § 5.5).

**(b) Care for spouse, son/daughter, or parent with a serious health condition (825.112(a)(3)).**
- **"Needed to care for"** covers both **physical and psychological care**: help with basic medical, hygienic, nutritional, or safety needs; transportation to appointments; providing psychological comfort and reassurance to a family member receiving inpatient or home care; filling in for other caregivers; and making arrangements for changes in care (e.g., a nursing home transfer). The employee **need not be the only available caregiver** (29 CFR 825.124(a)–(b)).
- Family definitions (29 CFR 825.122):
  - **Spouse** — husband or wife under the law of the state/place where the marriage occurred, including same-sex and common-law marriages (825.122(b)).
  - **Parent** — biological, adoptive, step, or foster parent, or anyone who stood *in loco parentis* to the employee as a child. **Parents-in-law are NOT covered** (825.122(c)). (Frequent user question — the tool must catch this.)
  - **Son or daughter** — biological, adopted, foster, stepchild, legal ward, or child of a person standing *in loco parentis*, who is **under 18**, or **18+ and "incapable of self-care because of a mental or physical disability"** (needs active assistance in 3+ activities of daily living or instrumental ADLs; disability per ADA) (825.122(d)). Adult children generally do NOT qualify unless the disability test is met (see Fact Sheet #28K).
  - ***In loco parentis*** — day-to-day care/financial support of a child; **no biological or legal relationship needed** (825.122(d)(3)). Works both directions: an employee may take leave for the person who raised them (Fact Sheets #28B, #28C). Siblings, grandparents, aunts/uncles are NOT covered as such — only if an in loco parentis relationship existed.
  - Employers may require **reasonable documentation of the family relationship** — even a simple employee statement suffices; originals must be returned (825.122(k)).

### 3.2 Birth, bonding, adoption, foster care (brief)

- Bonding leave is available to **both parents**, even if the child is healthy; the entitlement **expires 12 months after the birth or placement** (29 CFR 825.120(a)(1)–(2), 825.121(a)(2)).
- Leave may be taken **before** placement when absence is required for the adoption/foster process to proceed (counseling, court, travel, physical exams) (29 CFR 825.121(a)(1)).
- Incapacity due to **pregnancy and prenatal care** is a serious health condition of the mother (29 CFR 825.120(a)(4); 825.115(b)) — this belongs on WH-380-E, not the bonding track. A spouse may take leave to care for a pregnant spouse who is incapacitated, during prenatal care, or after birth if she has a serious health condition (29 CFR 825.120(a)(5)) — WH-380-F.
- **No medical certification may be required for bonding leave** (it isn't a serious health condition), though relationship documentation may be requested (Fact Sheet #28G; 29 CFR 825.305(a) limits certification to serious-health-condition/military reasons).
- Same-employer spouses: combined 12-week cap for birth/placement/parent-care reasons (29 CFR 825.120(a)(3), 825.121(a)(3)).

### 3.3 Military exigency (brief)

For the foreign deployment of a spouse, son, daughter, or parent: short-notice deployment, military events, urgent childcare and school activities, financial/legal arrangements, counseling, R&R (leave "can be used for a period of 15 calendar days beginning on the date the military member commences each instance of Rest and Recuperation leave" — 29 CFR 825.126(b)(6)(ii), verified against current eCFR text), post-deployment activities, parental care of the military member's parent (29 CFR 825.126(a)–(b); Fact Sheet #28M(c)). Certification uses form WH-384 (DOL forms page). May be taken intermittently (29 CFR 825.202(d)). Out of scope for v1 beyond recognition/redirect.

---

## 4. "Serious health condition" in depth (29 CFR 825.113–.115)

This definition is the gate for both WH-380-E and WH-380-F. The chat agent must be able to classify a user's situation into one (or more) of the six routes below, because the certification's answers track them.

**Master definition:** a serious health condition is "an illness, injury, impairment or physical or mental condition that involves **inpatient care** (825.114) **or continuing treatment by a health care provider** (825.115)" (29 CFR 825.113(a)). Both physical and **mental health** conditions can qualify (29 CFR 825.113(d); Fact Sheet #28P; see also DOL mental-health guidance at dol.gov/agencies/whd/fmla/mental-health).

**Key defined terms:**
- **Incapacity** = inability to work, attend school, or perform other regular daily activities due to the condition, its treatment, or recovery from it (29 CFR 825.113(b)).
- **Treatment** = includes examinations to determine if a serious health condition exists and evaluations of the condition; **excludes** routine physical, eye, or dental examinations (29 CFR 825.113(c)).
- **Regimen of continuing treatment** = e.g., a course of **prescription** medication (like an antibiotic) or therapy requiring special equipment (like oxygen). Over-the-counter medicine, bed rest, fluids, and exercise that can be initiated without a provider visit do **not** by themselves count (29 CFR 825.113(c)).
- **Health care provider** = MD/DO; podiatrist, dentist, clinical psychologist, optometrist, chiropractor (limited to manual spine manipulation to correct an X-ray-demonstrated subluxation); **nurse practitioner, nurse-midwife, clinical social worker, physician assistant**; Christian Science practitioner; any provider the employer's group health plan accepts for benefit claims; and foreign providers authorized in their country (29 CFR 825.125).
- **Telehealth:** a telemedicine visit counts as an in-person treatment visit if it meets three criteria — it must (1) include "an examination, evaluation, or treatment by a health care provider"; (2) "be permitted and accepted by state licensing authorities"; and (3) "generally, should be performed by video conference." Communication methods that do not meet these criteria — "a simple telephone call, letter, email, or text message" — are insufficient by themselves (DOL Field Assistance Bulletin No. 2020-8, Dec. 29, 2020, verified from the FAB PDF itself; restated in Fact Sheet #28P, March 2025).

### 4.1 Route 1 — Inpatient care (825.114)

**An overnight stay** in a hospital, hospice, or residential medical care facility — plus any period of incapacity or **any subsequent treatment in connection with** the inpatient care (29 CFR 825.114). One overnight admission qualifies the whole episode, including follow-up visits and at-home recovery (Fact Sheet #28P example: child admitted overnight for observation; mother's leave continues during home recovery). Even **elective** surgery qualifies if it requires or results in an overnight stay (Fact Sheet #28P example: voluntary kidney donation).

### 4.2 Route 2 — Incapacity of more than 3 days + continuing treatment (825.115(a))

The workhorse category for acute illness/injury. Requires **all** of:

1. **A period of incapacity of more than three consecutive, full calendar days** (29 CFR 825.115(a)) — note *calendar* days, not workdays, and *more than* three (i.e., at least 4); **and any subsequent treatment or period of incapacity relating to the same condition**; and
2. Either of the two treatment patterns:
   - **Two-visit rule:** in-person treatment **two or more times within 30 days of the first day of incapacity** by a health care provider (or nurse under direct supervision, or a provider of health care services such as a physical therapist on referral) (825.115(a)(1)); **or**
   - **One visit + regimen:** in-person treatment **at least once**, resulting in a **regimen of continuing treatment** under the provider's supervision — e.g., prescription medication (825.115(a)(2)).
3. **Timing rules that the chat agent must ask about:**
   - The **first (or only) in-person visit must occur within 7 days of the first day of incapacity** (825.115(a)(3)).
   - The **second visit (if relying on the two-visit rule) must occur within 30 days** of the first day of incapacity, unless **extenuating circumstances** exist — circumstances beyond the employee's control, e.g., the provider determines a second visit is needed but has no appointment available in the window (825.115(a)(1), (a)(5)).
   - **Whether** a second visit or regimen is needed is determined **by the health care provider**, not the employer (825.115(a)(4)).

**Examples:** flu with 4+ days out plus a doctor visit and follow-up telehealth appointment (Fact Sheet #28P, Tony example); an illness treated with a prescribed antibiotic after one visit (Fact Sheet #28P, Mira example — also shows the *caregiver* taking WH-380-F-type leave for the same episode).

### 4.3 Route 3 — Pregnancy or prenatal care (825.115(b))

**Any period of incapacity due to pregnancy or for prenatal care** (29 CFR 825.115(b), 825.120). Crucially, under 825.115(f), these absences qualify **even with no treatment during the absence and even if shorter than three days** — e.g., severe morning sickness (29 CFR 825.115(f); 825.120(a)(4)). Prenatal appointments themselves qualify (825.120(a)(4); 825.202(b)(1)). A spouse caring for the incapacitated pregnant employee qualifies under WH-380-F (825.120(a)(5)). Recovery from childbirth, including from a stillbirth, is covered (Fact Sheet #28P).

### 4.4 Route 4 — Chronic conditions (825.115(c))

A **chronic serious health condition** is one that:
1. Requires **periodic visits — defined as at least twice a year** — to a health care provider (or nurse under direct supervision) (825.115(c)(1));
2. **Continues over an extended period** (including recurring episodes of a single underlying condition) (825.115(c)(2)); and
3. **May cause episodic rather than continuing incapacity** — the regulation's own examples: **asthma, diabetes, epilepsy** (825.115(c)(3)).

Under **825.115(f)**, chronic-condition absences qualify **even if the person gets no treatment during the absence and the episode lasts less than three days** — the regulation's examples: an asthma attack, or a provider's instruction to stay home when the pollen count is high (29 CFR 825.115(f)). Fact Sheet #28P adds: morning asthma treatments for a child (30–40 minutes of leave), multiple sclerosis flare-ups (2–3 days every few months), outpatient treatment for a mood disorder. Migraines also fit here (Fact Sheet #28F: "Rajinder takes FMLA leave for migraine headaches which prevent him from working" — note 825.113(d) excludes only "headaches other than migraine").

**This is the category that generates most intermittent-leave certifications** — the WH-380 asks for frequency and duration of episodes precisely because of 825.115(c) + (f) (29 CFR 825.306(a)(7)).

### 4.5 Route 5 — Permanent or long-term conditions (825.115(d))

Incapacity that is **permanent or long-term due to a condition for which treatment may not be effective**. The person must be under the **continuing supervision** of a health care provider but **need not be receiving active treatment**. Regulatory examples: **Alzheimer's disease, a severe stroke, terminal stages of a disease** (29 CFR 825.115(d)). Fact Sheet #28P examples: caring for a spouse with terminal cancer; travel to care for a father with Alzheimer's (care includes emotional support and comfort — 825.124(a)).

### 4.6 Route 6 — Conditions requiring multiple treatments (825.115(e))

**Any period of absence to receive multiple treatments** (and recovery from them) by a health care provider or on referral, for:
1. **Restorative surgery after an accident or other injury**; or
2. **A condition that would likely result in incapacity of more than three consecutive full calendar days absent treatment** — regulatory examples: **cancer (chemotherapy, radiation), severe arthritis (physical therapy), kidney disease (dialysis)** (29 CFR 825.115(e)).

This category exists so that people whose *treatment* keeps them functional (dialysis, chemo) still qualify. Fact Sheet #28P examples: weekly physical therapy for severe knee arthritis; dialysis every Wednesday; chemotherapy and recovery.

### 4.7 What does NOT qualify — and the exceptions

From 29 CFR 825.113(d), unless complications arise, these are **examples of conditions that ordinarily do not meet the definition**:

- the common cold, the flu, ear aches, upset stomach, minor ulcers;
- headaches **other than migraine**;
- routine dental or orthodontia problems, periodontal disease;
- **cosmetic treatments** (e.g., most acne treatment, plastic surgery) — **unless inpatient hospital care is required or complications develop** (825.113(d)).

**Exceptions and traps the chat agent must know:**
- These are illustrations, not per-se exclusions. A cold or flu **can** qualify if it actually meets a route — e.g., 4+ days of incapacity plus the two-visit rule or a prescription regimen (825.113(d) "ordinarily, unless complications arise"; Fact Sheet #28P's flu example (Tony) qualifies).
- **Restorative dental or plastic surgery after an injury**, and **removal of cancerous growths**, ARE serious health conditions if the other conditions are met (825.113(d)).
- **Mental illness and allergies** may be serious health conditions if the criteria are met (825.113(d)).
- **Substance abuse** can be a serious health condition, but FMLA leave is only for **treatment** (by or on referral from a health care provider) — absence caused by *use* of the substance does not qualify. Leave to care for a covered family member in substance-abuse treatment also qualifies (29 CFR 825.119).
- Routine physical/eye/dental exams are not "treatment" (825.113(c)) — annual checkups are not FMLA events.

---

## 5. THE THREE LEAVE TYPES (the heart of this project)

FMLA leave comes in three usage patterns. The certification forms make the provider characterize the need in these terms, and the entitlement math differs by pattern.

### 5.1 Continuous leave

- **What it is:** the regulations do not define "continuous leave" as a term of art; it is the default — leave taken as **one uninterrupted block** ("a continuous block of leave," 29 CFR 825.300(d)(1)), as opposed to intermittent or reduced schedule leave (defined at 825.202(a)).
- **Typical uses:** surgery plus recovery, an extended hospitalization plus convalescence, pregnancy disability and postpartum recovery, a several-week block to care for a family member after a major medical event, bonding after birth/placement.
- **How duration is expressed:** as a start date and expected end date / probable duration. The certification must state "the approximate date on which the serious health condition commenced, and its probable duration" and, for the employee's own condition, "the likely duration" of the inability to perform job functions (29 CFR 825.306(a)(2), (a)(4)).
- Counting: each full workweek off = one workweek of entitlement; a holiday inside a full week off still counts as a full week (29 CFR 825.200(h)). Weeks when the employer's operations are shut down (plant closure, school break) do **not** count against the entitlement (825.200(h); Fact Sheet #28I).

### 5.2 Intermittent leave

- **Definition:** "FMLA leave taken in **separate blocks of time due to a single qualifying reason**" (29 CFR 825.202(a)). Blocks can run "from an hour or more to several weeks" (825.202(b)(1)).
- **Typical uses (825.202(b)(1)–(2); Fact Sheets #28, #28I, #28P):**
  - occasional **medical appointments** (e.g., an hour or two for a doctor visit or therapy);
  - **planned treatment courses** — chemotherapy several days at a time over six months, weekly physical therapy, dialysis every Wednesday;
  - **episodic flare-ups** of chronic conditions — asthma attacks, migraine days, MS flare-ups, mental health episodes (a few days at a time);
  - **prenatal exams and severe morning sickness** for a pregnant employee;
  - caregiving shifts — e.g., five hours every other Friday to take a parent to dialysis (Fact Sheet #28 Kayden example); the caregiver's need can be intermittent because care is shared with others (29 CFR 825.124(c)).
- **Medical-necessity requirement:** for serious-health-condition leave (own or family member's), intermittent or reduced schedule leave is available only when there is a **medical need** for leave that is "best accommodated" by that schedule (29 CFR 825.202(b)). The certification addresses the medical necessity (825.202(b), citing 825.306). Incapacity episodes from chronic conditions qualify **even without treatment during the episode** (825.202(b)(2), 825.115(f)). For **bonding** with a healthy child, intermittent/reduced schedule requires **employer agreement** (825.202(c), 825.120(b), 825.121(b)); exigency leave may always be intermittent (825.202(d)).
- **Scheduling planned treatment:** the employee "must make a reasonable effort to schedule the treatment so as not to disrupt unduly the employer's operations," subject to the provider's approval, and is expected to consult the employer before scheduling (29 CFR 825.203, 825.302(e)). On request, the employee must explain why the intermittent schedule is necessary and give the treatment schedule (825.302(f)).
- **Counting increments (825.205(a)):**
  - The employer must account for intermittent leave in **an increment no greater than the shortest increment it uses for any other form of leave, and never greater than one hour** (29 CFR 825.205(a)(1); Fact Sheet #28I: employees may use leave "in the smallest unit of time made available by their employer for other types of leave, as long as that smallest unit of time is not greater than an hour").
  - If different leave types use different increments (annual leave hourly, sick leave half-hourly), FMLA must use the **smallest** (half-hour) (825.205(a)(1)).
  - The entitlement may not be reduced by **more than the leave actually taken**, and the employee may not be forced to take more leave than necessary (825.205(a)(1)); an employee can never be charged FMLA time **while working** (825.205(a)(1)).
  - **Physical-impossibility exception:** where mid-shift start/stop is physically impossible (flight attendant, railroad conductor, sealed clean-room), the entire forced absence counts (825.205(a)(2)).
- **Employer's transfer option:** for **foreseeable planned treatment**, the employer may temporarily transfer the employee to an available alternative position (equivalent pay and benefits, not necessarily equivalent duties) that better accommodates recurring leave (29 CFR 825.204(a), (c)); transfers designed to discourage leave (day shift → graveyard, HQ → distant branch) are prohibited (825.204(d)); the employee returns to the same/equivalent job when intermittent leave is no longer needed (825.204(e)).
- **What the certification must estimate (the WH-380's frequency/duration fields):**
  - planned-treatment intermittent leave: "an estimate of the **dates and duration of such treatments and any periods of recovery**" (29 CFR 825.306(a)(6));
  - episodic conditions (own condition incl. pregnancy): "an estimate of the **frequency and duration of the episodes of incapacity**" (825.306(a)(7));
  - family-care intermittent leave: a statement that leave is medically necessary plus "an estimate of the **frequency and duration of the required leave**" (825.306(a)(8), 825.306(a)(5)).
  - Practical framing for the tool: frequency reads like "N episodes per week/month, lasting X hours/days each" — the estimate defines the envelope the employer will measure absences against at recertification (Fact Sheet #28G: employer may give the provider the absence record and ask if it is consistent with the certified pattern).

### 5.3 Reduced schedule leave

- **Definition:** "a leave schedule that **reduces an employee's usual number of working hours per workweek, or hours per workday**... normally from full-time to part-time" for a period of time (29 CFR 825.202(a)).
- **Typical uses:** phased return while recovering from a serious health condition ("not strong enough to work a full-time schedule," 825.202(b)(1)); part-days during a course of treatment; reduced hours to provide daily care to a family member; medically restricted hours during pregnancy.
- Same medical-necessity, scheduling, certification-estimate, and transfer rules as intermittent leave (825.202(b), 825.203, 825.204, 825.306(a)(6)–(8)).
- **Interaction with the 12-week entitlement — hours-based proration (825.205(b)):** only the time actually not worked counts. A full-time employee (8-hour days) working 4-hour days uses **1/2 week of FMLA per week**, so 12 weeks of entitlement stretches across 24 calendar weeks of the reduced schedule (29 CFR 825.205(b)(1)). Group health coverage continues throughout, even if the employer doesn't normally insure part-timers (29 CFR 825.702(c)(3)).

### 5.4 The entitlement computation rules common to all three (825.205(b)–(c))

- **The actual workweek is the unit.** "An employee does not accrue FMLA-protected leave at any particular hourly rate"; the entitlement is 12 workweeks, and the hours inside a workweek are whatever that employee would have worked (29 CFR 825.205(b)(1); Fact Sheet #28I). A 32-hour/week employee's week = 32 hours; a 50-hour/week employee's week = 50 hours (Fact Sheet #28: Sheila/Kayden examples).
- **Proration:** leave taken ÷ hours the employee would otherwise have worked that week = fraction of a week used. 8 hours off from a 40-hour week = 1/5 week; 10 hours off from a 30-hour week = 1/3 week (29 CFR 825.205(b)(1)).
- **Hours conversion:** employers may convert to hours if it "equitably reflects the employee's total normally scheduled hours" — e.g., a 50-hour/week schedule converts to a **600-hour** annual entitlement (825.205(b)(1); Fact Sheet #28I).
- **Schedule changes:** a permanent/long-term schedule change made before the FMLA notice (for non-FMLA reasons) resets the baseline (825.205(b)(2)).
- **Variable schedules:** if hours vary so much the employer cannot tell what the employee would have worked, use the **weekly average over the 12 months before the leave**, counting weeks with any type of leave taken (825.205(b)(3)).
- **Overtime:** *required* overtime not worked for an FMLA reason counts against the entitlement (48-hour required week, works 40 → 8 hours = 1/6 week used); *voluntary* overtime not worked may **not** be counted (825.205(c); Fact Sheet #28I).
- **Holidays/shutdowns:** full week off = full week counted, holiday or not; partial-week leave → holiday doesn't count unless the employee was scheduled to work it; employer shutdown weeks don't count (825.200(h); Fact Sheet #28I).

### 5.5 How each type is designated on the certification

The regs (29 CFR 825.306(a)) require the medical certification to distinguish the patterns, and WH-380-E/F implement exactly these items (825.306(b) — DOL's optional forms "reflect certification requirements"; employers using their own forms may not demand more than §§ 825.306–.308 allow):

| Leave pattern | What the provider must supply | Cite |
|---|---|---|
| Continuous (own condition) | Date condition began, probable duration; facts showing inability to perform essential job functions and its likely duration | 825.306(a)(2)–(4) |
| Continuous (family care) | Same medical facts + statement patient needs care + estimate of frequency and duration of the care period | 825.306(a)(5) |
| Intermittent/reduced — planned treatment | Medical necessity + estimated dates/duration of treatments and recovery periods | 825.306(a)(6) |
| Intermittent/reduced — episodic (own condition, incl. pregnancy) | Medical necessity + estimated frequency and duration of episodes of incapacity | 825.306(a)(7) |
| Intermittent/reduced — family care | Statement that intermittent leave is medically necessary for the care + estimated frequency and duration | 825.306(a)(8) |

Other certification facts the tool needs (29 CFR 825.305; Fact Sheet #28G, March 2025):
- Employer may require certification for serious-health-condition leave; in most cases it **should** request it within **5 business days** of the leave notice (or leave start if unforeseen), and may request it later only if it "has reason to question the appropriateness of the leave or its duration" (825.305(a)–(b) — the regulation says "should," not "must"; a later request is not automatically invalid).
- Employee has **15 calendar days** to return it, extended when not practicable despite diligent good-faith efforts, or if the employer allows more (825.305(b)).
- **Incomplete/insufficient** certifications: employer must say in writing what's missing and give **7 calendar days** to cure (825.305(c)).
- Failure to provide certification at all → leave may be denied (825.305(d), 825.313).
- **Annual certification** may be required when a condition spans leave years (825.305(e)).
- **Diagnosis is not required** on a certification; no genetic information (GINA) may be sought (Fact Sheet #28G).
- Employer may seek **authentication/clarification** only through an HR professional, leave administrator, management official, or another health care provider — **never the employee's direct supervisor** (Fact Sheet #28G; 29 CFR 825.307).
- **Second/third opinions** at the employer's expense; third opinion (jointly selected provider) is final; employee is provisionally protected while opinions are pending (Fact Sheet #28G; 29 CFR 825.307).
- **Recertification**: generally no more often than every 30 days and only with an absence; if the certified duration is longer than 30 days, generally wait it out — but every 6 months in all cases; earlier if extension requested, circumstances change significantly, or the employer doubts validity; employer may ask the provider whether the absence pattern is consistent with the certification (Fact Sheet #28G; 29 CFR 825.308).

### 5.6 The four methods for the 12-month period (825.200(b)) and why they matter

The employer chooses ONE method, applied uniformly to all employees (29 CFR 825.200(b), (d)(1)):

1. **Calendar year** (825.200(b)(1)).
2. **Any fixed 12-month "leave year"** — fiscal year, state-law year, or employee anniversary year (825.200(b)(2)).
3. **Look-forward:** 12 months measured forward from the first day FMLA leave is taken; the next period starts with the first FMLA use after the prior period ends (825.200(b)(3), (c)).
4. **Rolling look-back:** 12-month period measured **backward from each date FMLA leave is used**; available leave = 12 weeks minus whatever was used in the immediately preceding 12 months (825.200(b)(4), (c)).

**Why it matters to employees (the tool should explain):**
- Under **calendar/fixed-year** methods, an employee can lawfully **"stack" up to 24 weeks back-to-back** — 12 weeks at the end of one leave year plus 12 at the start of the next (825.200(c)).
- Under the **rolling method**, stacking is impossible; employees **"fall in and out of FMLA protection based on their FMLA usage in the prior 12 months,"** recouping leave day-by-day as old usage rolls off (825.200(c); Fact Sheet #28H Patricia timeline example). Example from the reg: an employee who used 4 weeks each starting Feb 1, Jun 1, and Dec 1, 2008 has nothing left until Feb 1, 2009, then recoups one day per day (825.200(c)).
- **Employer never chose a method?** The method **most beneficial to the employee** applies until the employer implements one with 60 days' notice (825.200(e)).
- **Changing methods** requires **60 days' notice** to all employees and a transition preserving full benefit under whichever method is better for the employee; methods may never be changed to avoid the Act (825.200(d)(1)).
- Multi-state employers may follow a state-mandated method in that state and another method elsewhere (825.200(d)(2)).
- The employer must tell the employee the applicable 12-month period in the **Rights and Responsibilities notice** (825.300(c)(1)(i); Fact Sheet #28H).
- The military-caregiver "single 12-month period" is always look-forward from first use, regardless of the employer's method, and unused caregiver leave is forfeited at its end (825.200(f), 825.127(e)(1)).

---

## 6. Entitlement math — worked examples

All computations follow 29 CFR 825.205(b)–(c) and Fact Sheet #28I. The general formula for a partial week:

> **fraction of week used = FMLA hours taken that week ÷ hours the employee would have worked that week (all leave counted as if worked)**

1. **Intermittent, 2 days/week (the task's example).** Employee works 40 hrs/week (five 8-hour days) and takes 2 days (16 hours) of FMLA per week for chemotherapy side effects. Each week uses 16/40 = **2/5 of a week**. The 12-workweek entitlement is consumed at 0.4 week/week, so it supports **30 calendar weeks** of this pattern (12 ÷ 0.4). In hours: 12 × 40 = 480 hours; 480 ÷ 16 = 30 weeks. If a leave year ends and the employee remains eligible with a new certification if required, the pattern can continue into the new year's entitlement (825.200(b); 825.305(e)).
2. **Single day off.** Same employee takes one 8-hour day: 8/40 = **1/5 week** used (825.205(b)(1), verbatim example).
3. **Reduced schedule, half days.** Full-time employee (8-hour days) works 4-hour days: uses **1/2 week per week**; 12 weeks lasts **24 calendar weeks** (825.205(b)(1)).
4. **Part-time employee.** Works 30 hrs/week, reduced to 20: the 10 hours off = **1/3 week per week**; entitlement lasts 36 calendar weeks (825.205(b)(1)).
5. **Hours conversion.** Regular 50-hr/week schedule → entitlement may be tracked as **600 hours** (50 × 12) (Fact Sheet #28I). A 32-hr/week employee gets 32 × 12 = 384 hours — *not* 480. Never assume a 480-hour entitlement; it depends on the employee's actual schedule (825.205(b)(1)).
6. **Required overtime.** Employee normally must work 48 hrs/week; a serious health condition limits them to 40. The 8 unworked required-overtime hours = **1/6 week per week** (48-hour denominator) (825.205(c)).
7. **Variable schedule.** Hours vary unpredictably → use the weekly average of hours scheduled over the prior 12 months (including all leave hours) as the denominator (825.205(b)(3)).
8. **Holiday inside a full week off** counts (week = 1 week); holiday inside a partial-leave week doesn't, unless the employee was scheduled to work it (825.200(h); Fact Sheet #28I Mavis/Dario examples).
9. **Appointment increments.** Employer accounts for sick leave in 15-minute units → a 1-hour appointment consumes exactly 1 hour (4 units); if the employer's smallest unit for any leave is 1 day, FMLA must still be measured in increments **no greater than 1 hour** (825.205(a)(1)).

**Implementation note for the tool:** the entitlement is *not* a bank of hours fixed at 480; it is 12 × (employee's actual workweek), prorated per week of use. Any calculator UI must first establish the user's normal weekly hours (or 12-month average for variable schedules).

---

## 7. Notice obligations (both directions)

### 7.1 Employee notice to employer

- **Foreseeable leave (expected birth, placement, planned treatment): at least 30 days' advance notice.** If 30 days isn't practicable (change in circumstances, medical emergency, unknown start date), notice "as soon as practicable" (29 CFR 825.302(a)).
- **"As soon as practicable"** = as soon as both possible and practical; when the need arises under 30 days out, ordinarily **the same day or the next business day** (825.302(b)).
- **Unforeseeable leave:** notice as soon as practicable under the circumstances, generally within the time the employer's usual call-in policy requires; a spokesperson (spouse, adult family member) may give notice if the employee can't (29 CFR 825.303(a)).
- **Content:** enough information for the employer to reasonably determine FMLA may apply (condition renders employee unable to work; hospitalization overnight; under continuing care of a provider; family member unable to perform daily activities; anticipated timing/duration). First time: no need to mention "FMLA." **For a reason previously certified, the employee must specifically reference the qualifying reason or FMLA.** "Calling in 'sick' without providing more information" is NOT sufficient. Employees must answer the employer's follow-up questions or risk denial (29 CFR 825.302(c), 825.303(b)).
- **Employer procedures:** employees must follow the employer's usual and customary call-in/leave-request procedures absent unusual circumstances (825.302(d), 825.303(c)).
- **Planned treatment:** consult with the employer first and make a reasonable effort to schedule so as not to unduly disrupt operations, subject to the provider's approval (825.302(e), 825.203).
- **Consequences of employee notice failure (825.304):** if the need was clearly foreseeable 30 days out and the employee gave late notice with no reasonable excuse, the employer may **delay FMLA coverage until 30 days after notice was given** (825.304(b)); for shorter-notice failures, coverage may be delayed by roughly the amount of the delay (825.304(c)–(d)). Delay requires that the employee had actual notice of FMLA requirements via the posted/handbook general notice (825.304(a)). Employers may waive notice rules (825.304(e)).

### 7.2 Employer notices to employee (the WH-381/WH-382 pipeline)

Sequence (29 CFR 825.300; Fact Sheet #28D "Employer Notification Requirements"; forms page):

1. **General notice:** posted FMLA poster (WHD Publication 1420) + handbook/new-hire distribution; electronic posting can suffice. Willful posting violations: civil money penalty **not to exceed $216 per offense** (current eCFR text, 825.300(a), as adjusted through Jan. 2025 inflation rulemaking).
2. **Eligibility notice — within 5 business days** of the leave request (or learning leave may be FMLA-qualifying), absent extenuating circumstances; states eligible/not eligible, and **if not eligible, at least one reason why** (e.g., months employed, hours of service, worksite headcount). May be oral or written; **optional Form WH-381** (29 CFR 825.300(b)). Eligibility for a given reason is set at the first instance of leave for that reason and holds for that reason all leave year (825.300(b)(1)).
3. **Rights and responsibilities notice** — written, provided each time the eligibility notice is given (WH-381 combines both): the applicable 12-month period, certification requirements and consequences, substitution of paid leave rules, premium-payment arrangements during leave, key-employee status, restoration rights, potential liability for premiums if the employee doesn't return (29 CFR 825.300(c)).
4. **Designation notice — written, within 5 business days** of having enough information (typically after certification is returned): leave designated FMLA or not; substitution of paid leave; fitness-for-duty certification requirement (with essential-functions list if it must address them); **optional Form WH-382** (29 CFR 825.300(d)). The **employer**, not the employee, is always responsible for designating leave as FMLA (825.301(a)).
5. **Amount counted:** the designation notice must state the amount of leave counted against the entitlement if known; for unforeseeable intermittent leave, the employer must report leave counted **on the employee's request, no more than once per 30 days** if leave was taken, with oral notice confirmed in writing by the next payday (a pay-stub notation suffices) (29 CFR 825.300(d)(6)).

**Consequences of employer notice failures:** failure to follow 825.300's notice rules "may constitute an interference with, restraint, or denial" of FMLA rights, exposing the employer to lost compensation/benefits, actual monetary losses, and equitable relief (29 CFR 825.300(e)). Retroactive designation is allowed only with proper notice and **only if the failure caused no harm** — otherwise the employee's remedies turn on showing harm (e.g., would have arranged alternative care to preserve leave) (29 CFR 825.301(d)–(e)).

**Chat-agent guidance:** users should be told (a) give notice early and follow the employer's call-in rules; (b) after the first certification, say "FMLA" or name the certified condition when calling out; (c) expect WH-381 within 5 business days, then a certification request with a 15-day clock, then WH-382; (d) keep copies of everything.

---

## 8. Pay, benefits, reinstatement, key employees

### 8.1 Substitution of paid leave (825.207)

- FMLA leave is unpaid, but the **employee may elect, or the employer may require,** substitution of accrued paid leave (vacation, PTO, sick, personal) so it runs **concurrently** with FMLA (29 CFR 825.207(a)). "Substitute" = the paid leave and the FMLA leave cover the same days; it does not extend total leave.
- The employee must be told of any procedural requirements of the paid-leave policy; failing them forfeits only the **pay**, never the unpaid FMLA leave itself (825.207(a)).
- Paid leave used for a non-FMLA reason doesn't touch the FMLA entitlement (825.207(c)).
- **Disability plans and workers' compensation:** leave paid by a disability plan or workers' comp is not "unpaid," so neither side can force substitution of accrued paid leave; the parties may agree to top-ups where state law permits. The absence still counts against FMLA if designated (825.207(d)–(e)).
- An employee on FMLA who declines a workers'-comp **light duty** offer may lose comp payments but keeps the right to remain on unpaid FMLA until the entitlement is exhausted (825.207(e), 825.702(d)(2), 825.220(d)).

### 8.2 Benefits during leave (825.209, 825.212–.213)

- Group health coverage (including dental, vision, mental health, FSA components) must be **maintained on the same conditions** as active employment, including family coverage, plan changes, and open-enrollment opportunities (29 CFR 825.209(a)–(d)).
- Employees must keep paying their normal share of premiums; the obligation to maintain coverage ends if the employment relationship would have ended anyway, the employee says they're not returning, or the entitlement is exhausted (825.209(f)).
- If the employee **fails to return** after leave, the employer may recover its share of premiums paid during unpaid FMLA leave — but NOT if the non-return is due to the continuation/recurrence/onset of the serious health condition or other circumstances beyond the employee's control; returning for 30 calendar days counts as returning (29 CFR 825.213(a), (c)).
- Non-health benefits during leave follow the employer's policy for equivalent non-FMLA leave; on return, all benefits resume at the same level with **no requalification** (no new physicals, waiting periods, or preexisting-condition exclusions) (825.209(h), 825.215(d)(1)); unpaid FMLA leave is not a break in service for pension vesting/eligibility (825.215(d)(4)).

### 8.3 Reinstatement (825.214–.216)

- On return, the employee is entitled to the **same position or an equivalent one** — "virtually identical" pay (including shift differentials, expected overtime, bonuses per policy), benefits, shift/schedule, worksite (same or geographically proximate), duties, and status — even if the employee was replaced or the job restructured during leave (29 CFR 825.214, 825.215). De minimis intangible differences are tolerated (825.215(f)).
- **Limits:** no greater rights than continuous employment would have given — layoffs, shift eliminations, and end-of-project terminations that would have happened anyway defeat restoration (employer's burden to prove) (825.216(a)). Restoration can be denied for fraudulently obtained leave (825.216(d)), and delayed for failure to provide a required fitness-for-duty certification (825.216(b), 825.312). If the employee cannot perform an essential function at the end of leave, FMLA itself gives no right to another position — but the **ADA may** (825.216(c), 825.702).

### 8.4 Key employee exception (brief) (825.217–.219)

- A **key employee** is a **salaried**, FMLA-eligible employee **among the highest-paid 10%** of all employees (salaried or not) within 75 miles of the worksite, determined when leave is requested (29 CFR 825.217).
- The employer may deny **restoration** (never the leave itself or health benefits during it) only if reinstatement would cause "**substantial and grievous economic injury**" to operations — a standard more stringent than ADA undue hardship (29 CFR 825.218(a), (d)).
- Strict written-notice choreography is required (key-employee status at leave notice; injury determination in person/certified mail; opportunity to return; right to request reinstatement anyway); an employer that skips the notices loses the defense (29 CFR 825.219; 825.300(c)(1)(v)). Rare in practice — the tool should mention it only if the user says they've been told they're a "key employee."

---

## 9. Interaction with state programs, ADA, workers' comp (brief — v1 scope flag)

**Out of scope for v1, but the tool SHOULD warn users these regimes may apply on top of the FMLA.**

- **State family/medical leave laws:** FMLA sets a **floor, not a ceiling** — nothing in it supersedes more generous state or local law (29 CFR 825.701(a)). Employees need not designate which law their leave falls under; employers must comply with both; leave qualifying under both counts against both entitlements simultaneously (825.701(a)). Many states also run **paid family and medical leave insurance programs** (e.g., CA, NY, WA, NJ, MA, CO, OR, CT and others — list UNVERIFIED here; verify in a dedicated state-programs research doc) that pay wage replacement while FMLA protects the job. The chat agent should always say: "Your state may offer paid leave or broader family definitions (e.g., grandparents, siblings, in-laws) — check your state program."
- **ADA:** "serious health condition" and ADA "disability" are **different concepts analyzed separately**; a user may have rights under both. ADA can require leave beyond FMLA's 12 weeks as a reasonable accommodation (no fixed limit, barring undue hardship), reinstatement to the *same* job, or other accommodations; FMLA provides the stronger health-insurance-continuation right (29 CFR 825.702(a)–(c)). The employer must give whichever law's benefit is greater (825.702(a)).
- **Workers' compensation:** a work injury can be a serious health condition; comp absence and FMLA leave **run concurrently if the employer designates**; no forced substitution of paid leave while comp pays; declining light duty preserves unpaid FMLA leave but may end comp payments (29 CFR 825.702(d)(2), 825.207(e)).
- **Pregnancy:** Title VII/PDA (and, post-2023, the Pregnant Workers Fairness Act — PWFA is not addressed in Part 825; UNVERIFIED in this research pass) can protect employees who fail FMLA eligibility tests (29 CFR 825.702(f)).
- **USERRA:** military service months/hours count toward FMLA eligibility (29 CFR 825.702(g), 825.110(b)(2)(i), (c)(2)).

---

## 10. Glossary for the chat agent (plain language, with citations)

| Term | Plain-language explanation | Cite |
|---|---|---|
| **FMLA** | Federal law (1993) giving eligible workers unpaid, job-protected leave for family and medical reasons, with health insurance continued. | 29 U.S.C. 2601 et seq.; 29 CFR 825.100 |
| **WHD** | DOL's Wage and Hour Division — administers and enforces the FMLA for most workers. | Fact Sheet #28 |
| **Covered employer** | Private employer with 50+ employees in 20+ workweeks this or last calendar year; any public agency; any public or private K-12 school. | 825.104(a) |
| **Eligible employee** | Worked for this employer 12 months (not necessarily in a row) + 1,250 hours in the last 12 months + worksite has 50+ employees within 75 miles. | 825.110(a) |
| **Worksite** | The location you report to or get assignments from — not your home, even if you work remotely. | 825.111(a)(2) |
| **Leave year / 12-month period** | The employer-chosen 12-month window (calendar, fixed, look-forward, or rolling) in which your 12 weeks live. | 825.200(b) |
| **Rolling method** | Look back 12 months from each day of leave; available leave = 12 weeks minus what you used in that window. | 825.200(b)(4), (c) |
| **Entitlement / 12 workweeks** | 12 of *your* workweeks — based on the hours you actually work, not a fixed 480 hours. | 825.200(a), 825.205(b) |
| **Serious health condition** | An illness, injury, impairment, or physical/mental condition involving either an overnight facility stay or "continuing treatment" by a health care provider. | 825.113(a) |
| **Incapacity** | Being unable to work, attend school, or do other regular daily activities because of the condition, its treatment, or recovery. | 825.113(b) |
| **Inpatient care** | An overnight stay in a hospital, hospice, or residential medical facility, plus related incapacity/follow-up treatment. | 825.114 |
| **Continuing treatment** | Any of five patterns: 3+ days' incapacity with the visit rules; pregnancy/prenatal; chronic condition; permanent/long-term condition; multiple treatments. | 825.115 |
| **Two-visit rule** | For the "more than 3 days" route: first in-person visit within 7 days of incapacity starting; second within 30 days (or one visit + a prescribed regimen). | 825.115(a) |
| **Regimen of continuing treatment** | Provider-directed course of treatment, like prescription medication or oxygen — OTC meds and bed rest alone don't count. | 825.113(c) |
| **Chronic condition** | Ongoing condition needing provider visits at least 2×/year that can flare up episodically (asthma, diabetes, epilepsy, migraine, many mental health conditions). Flare-up days count even with no doctor visit. | 825.115(c), (f) |
| **Health care provider** | Doctors (MD/DO), plus PAs, NPs, nurse-midwives, clinical social workers, clinical psychologists, dentists, podiatrists, optometrists, limited chiropractors, and some others. | 825.125 |
| **Continuous leave** | Leave taken in one unbroken block (e.g., surgery + recovery). | 825.300(d)(1) ("continuous block of leave"); 825.202(a) by contrast |
| **Intermittent leave** | Leave in separate blocks of time — hours to weeks — for one qualifying reason (appointments, treatments, flare-ups). | 825.202(a), (b)(1) |
| **Reduced (leave) schedule** | Temporarily working fewer hours per day or week (e.g., half-days while recovering). | 825.202(a) |
| **Medically necessary** | For intermittent/reduced leave for a health condition: a medical need best handled by that schedule, as shown in the certification. | 825.202(b), 825.302(f) |
| **Increment** | The smallest chunk of FMLA time your employer can count — the shortest unit it uses for any other leave, never more than 1 hour. | 825.205(a)(1) |
| **Certification (WH-380-E / WH-380-F)** | The medical form your (or your family member's) provider completes to support the leave; -E is for your own condition, -F for a family member's. Any format with the same information must be accepted. | 825.305, 825.306(b); forms page |
| **15-day rule** | You normally get at least 15 calendar days to return the certification; more if you're diligently trying and can't. | 825.305(b) |
| **Cure period** | If the form is incomplete or vague, the employer must say in writing what's missing and give 7 calendar days to fix it. | 825.305(c) |
| **Recertification** | Periodic re-verification — generally at most every 30 days (with an absence), or every 6 months for long/indefinite conditions. | 825.308; FS #28G |
| **Second/third opinion** | Employer-paid checks on a certification it doubts; the jointly chosen third provider's opinion is final. | 825.307; FS #28G |
| **Eligibility notice (WH-381)** | Employer's notice — within 5 business days of your request — saying whether you're eligible, and if not, why. | 825.300(b) |
| **Rights & responsibilities notice** | Written notice (combined into WH-381) of the leave year, certification duties, paid-leave substitution, premium payments, restoration rights. | 825.300(c) |
| **Designation notice (WH-382)** | Employer's written decision — within 5 business days of having enough information — that leave is (or isn't) FMLA, and how much counts. | 825.300(d) |
| **Substitution of paid leave** | Running accrued vacation/sick/PTO at the same time as FMLA so some of the leave is paid; you can elect it, or your employer can require it. | 825.207(a) |
| **Restoration / reinstatement** | Your right to return to the same or a virtually identical job (pay, benefits, shift, location, duties). | 825.214, 825.215 |
| **Equivalent position** | "Virtually identical" in pay, benefits, and working conditions, with substantially similar duties and status. | 825.215(a) |
| **Key employee** | Salaried employee in the top 10% of pay within 75 miles; in rare cases restoration (not leave) can be denied to prevent "substantial and grievous economic injury." | 825.217, 825.218 |
| **Fitness-for-duty certification** | Provider's statement that you can return to work; only allowed under a uniform policy, with advance notice, about the condition that caused the leave. | 825.312; FS #28G |
| **In loco parentis** | Someone who acted as a parent (day-to-day care or financial support) — no blood or legal tie needed; works for both "parent" and "child" definitions. | 825.122(c)–(d) |
| **Needed to care for** | Physical care, transport, arranging care, or psychological comfort for the family member; you needn't be the only possible caregiver. | 825.124 |
| **Qualifying exigency** | Non-medical leave for events triggered by a spouse's/child's/parent's foreign military deployment. | 825.126 |
| **Military caregiver leave** | Up to 26 workweeks in a single 12-month period to care for a seriously injured/ill servicemember or recent veteran (forms WH-385/WH-385-V). Out of scope v1. | 825.127 |
| **Interference / retaliation** | An employer may not block, discourage, or punish FMLA use — including counting FMLA absences under no-fault attendance policies. | 825.220 |

---

## Appendix A. Section map of 29 CFR Part 825 (for deep-dive research docs)

- **Subpart A — Coverage:** 825.100–.102 (purpose, definitions), .104–.107 (covered employer, employee counting, joint/integrated employers, successors), .110–.111 (eligibility; 50/75 rule), .112 (qualifying reasons), .113–.115 (serious health condition), .119 (substance abuse), .120–.121 (pregnancy/birth; adoption/foster), .122 (family definitions), .123 (unable to perform), .124 (needed to care for), .125 (health care provider), .126–.127 (military exigency; military caregiver).
- **Subpart B — Leave entitlements:** 825.200 (amount; 12-month methods; holidays), .201 (bonding timing), .202–.205 (intermittent/reduced schedule; scheduling; transfer; increments and calculation), .207 (substitution of paid leave), .209–.213 (benefits; premiums; recovery), .214–.216 (restoration; equivalent position; limits), .217–.219 (key employees), .220 (protections).
- **Subpart C — Rights/obligations:** 825.300 (employer notices), .301 (designation), .302–.304 (employee notice), .305–.308 (certification, content, authentication/clarification/opinions, recertification), .309–.310 (military certifications), .311–.313 (status reports, fitness-for-duty, failure to provide), plus enforcement (Subpart D), recordkeeping (825.500), **schools (Subpart F, 825.600–.604 — special intermittent-leave and end-of-term rules for instructional employees; flag teachers as a special case)**, other laws (Subpart G, 825.700–.702), definitions (825.800), airline crews (825.801–.803).

## Appendix B. Verification notes

- CFR quotations and cites: extracted from the eCFR API full-text XML of Part 825, dated 2026-07-23 (most recent issue date at retrieval time). ecfr.gov and dol.gov both block non-browser fetchers; the eCFR API worked directly, and DOL pages were captured via dol.gov (FS #28) and Internet Archive snapshots of dol.gov from June 2026 (other fact sheets, forms page).
- Fact sheet revision dates as displayed: #28 (March 2025), #28G (March 2025), #28H (January 2024), #28I (March 2025), #28P (March 2025). DOL reorganized fact sheet content in the March 2025 refresh (e.g., #28G is now "Medical Certification..." and the serious-health-condition explainer moved to new **#28P**; a **#28Q** covers birth/placement; **#28M(a)/(b)/(c)** cover military caregiver/exigency).
- Items marked **UNVERIFIED** above: the current roster of state paid-leave programs; PWFA specifics. Each needs its own research pass before the tool asserts it. (Resolved during verification, 2026-07-26: the FAB 2020-8 telemedicine criteria are now verified from the bulletin itself — see § 4; the 15-day R&R exigency detail is verified against 29 CFR 825.126(b)(6)(ii) — see § 3.3.)
