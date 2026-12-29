# Changes: rd-tax-claim v1.0.1 single file, agency-owner version, and Grok Bot skill

Built 29 December 2026 from `source-single-file.md` (unchanged). Nothing was pushed, saved as a skill, or sent to anyone.

## Files

Working filenames below were renamed on publication: `rd-tax-claim-single-file-updated.md` is published as `claude/rd-tax-claim-agency/SKILL.md`, and `grok-skill/SKILL.md` as `grok/SKILL.md`.

- `rd-tax-claim-single-file-updated.md`: the attached Claude skill, single-file version, with the additions below.
- `grok-skill/SKILL.md`: a Grok Bot skill version of the same content, with the reference material inline.
- `CHANGES.md`: this list.

## Added to `rd-tax-claim-single-file-updated.md`

**Agency-owner framing**
- Frontmatter description rewritten for owners of marketing, paid-media and digital agencies and their adviser, mentioning AI software and workflows, client builds, the early claim notification check and read-only Xero access.
- Intro: a new paragraph saying this version is for agency owners and their adviser, and what agency material it adds. Generic, no company facts.

**Claim notification (pre-notification)**
- New prominent section near the top, before Guardrails: "Claim notification (pre-notification) — check this first". Covers who must notify and the exceptions, the deadline and how to calculate it per period of account (with HMRC's examples), what the form asks for, who can submit it (company representative or agent), the consequence (claim invalid without a valid notification, with the second route of filing the claim itself by the last date), a reminder for agency owners to diarise it at the start of the period, and the post-1 April 2027 position already in the file.
- Subsection "Worked practice notes", since filled in; see "Claim notification worked example added to both skill files" below.
- New workflow step (a1), straight after (a) Scheme and before (b) Deadlines.
- Output items 1 and 3 now include the notification result, window dates and the next date to diarise.
- "What to read" table: new rows for the notification section, Xero access section 7, and the agency sections.

**Xero access**
- Guardrail on accounting data expanded: section 7, never type or store passwords, codes, keys or tokens, never pay or delete or change settings, Xero output is candidate costs.
- Workflow (d): new paragraph on the three access routes in order of preference, with the Dear CFO plugin link.
- `references/xero-data-plan.md`: agency pointers added to section 1, and new section 7:
  - 7.1 Xero data needed, reports, periods, and agency-typical accounts and tracking categories.
  - 7.2 Read-only access, Xero user roles (Viewer, formerly Read Only; Administrator, formerly Advisor; Standard + reports; payroll access), and API OAuth 2.0 read scopes, including the granular scopes.
  - 7.3 Routes: (a) connector (Dear CFO or custom MCP), (b) browser signed in by the user, (c) user exports, with the list of reports and settings.
  - 7.4 Hard rules.
  - 7.5 What Xero cannot supply.

**Agency AI qualification**
- `references/qualification.md`: new section "Agency AI software and workflows" before "Competent professional". Covers CIRD81970's split between R&D into AI, AI used in other R&D, and mere deployment or adoption; extra interview questions; candidates if evidenced; red flags usually routine for an agency (AI adoption, wiring up off-the-shelf LLM APIs, prompt tweaking, model selection, no-code workflows and martech configuration, dashboards, campaign optimisation and creative, routine client delivery, "we built an AI agent" narratives).
- Workflow (c) points to it.

**Agency costs and client builds**
- `references/costs.md`: new sections "Agency costs: AI builds, client work and freelancers" (staff split between billable and R&D time, freelancers and EPWs, overseas contractors, connected parties, software, cloud and data, LLM API and token costs) and "Agency client builds and internal tools" (contracted-out rules for accounting periods beginning on or after 1 April 2024 under merged RDEC and ERIS, irrelievable clients, pre-contract work, internal tools, transitional provisions, legacy periods, and a table of starting points).
- Workflow (e) points to them.

**Test cases**
- `references/test-cases.md`: new cases 9 (agency internal LLM tool, adoption mixed with R&D, missed notification), 10 (agency builds an AI product for a client, contracted-out question, overseas freelancer) and 11 (staff split, utilisation report, Xero exports).

**Sources**
- `references/sources.md`: new tables for the agency sources (CIRD81970, 81960, 81980, 161000, 162000, 163000, 165000, 134000, 135000, CTA09/S1125, notification page, CIRD183000) and Xero access sources.

Everything else is unchanged. The CFO's suggested 1.0.2 changes were not added.

## Added in `grok-skill/SKILL.md`

- Frontmatter `name: rd-tax-claim` and a one-line description for when to use it.
- Same content as the updated single file, including all additions above.
- New section "How this Grok Bot skill works": read the whole file, arithmetic with Shell and Python, read uploaded exports without editing them, deliverable is a markdown file attached to the reply, never send or submit anything.
- Workflow (d): "Getting Xero access with Grok Bot tools": check GetMcpServerStatus and GetDynamicTools; if none, SearchPlugins for Xero and offer Dear CFO or a custom MCP through the normal connect card; otherwise offer the browser with a computerUse subagent, user signs in and does 2FA, read-only views and exports; otherwise ask for exports.
- Section 2 of the Xero data plan, step 5, points Grok Bot to that order.
- `# File: references/...` headings renamed to `# Reference: ...`. References in the text to `references/<name>.md` mean those sections.

## Verified on 29 December 2026

- Xero scopes and granular scopes: https://developer.xero.com/documentation/oauth2/scopes
- Journals endpoint restrictions: https://developer.xero.com/documentation/api/journals/
- Role renames in July 2026: https://blog.xero.com/product-updates/user-permissions/
- Viewer role: https://central.xero.com/s/article/Read-Only-role
- Report access roles: https://central.xero.com/s/article/Profit-and-Loss-New and https://central.xero.com/s/article/Account-Transactions-report-New
- Export formats and roles: https://central.xero.com/s/article/Export-or-print-a-report
- Payroll access: https://central.xero.com/s/article/Payroll-Admin-access and https://central.xero.com/s/article/Payroll-Activity-Summary-report-UK
- AI and token costs: https://www.gov.uk/hmrc-internal-manuals/corporate-intangibles-research-and-development-manual/cird81970
- Contracted-out R&D: CIRD161000, CIRD162000, CIRD163000, CIRD165000
- Claim notification: gov.uk notification page (updated 29 October 2026) and CIRD183000

## Not verified, or taken from the brief

- Whether a Xero Viewer can see payroll or the chart of accounts. Marked unverified in the files.
- Whether any particular connector has access to the Journals endpoint. Marked unverified.
- The Dear CFO plugin's behaviour (read-only, reads QuickBooks or Xero through the user's Dear CFO login) and the statement that there is no first-party Xero connector in the plugin catalog come from the brief. I did not independently confirm them.
- HMRC pages checked do not name prompts, LLM APIs, Zapier or Make. The files say the treatment of those is an application of the general rules and case studies, and mark prompt tweaking **check with adviser**.
- Whether a particular overseas or non-corporate client is an "irrelievable client" is left to the adviser.
- CFO notification form observations are labelled as practice notes; see the list below.

## Claim notification worked example added to both skill files

29 December 2026. In `rd-tax-claim-single-file-updated.md` and `grok-skill/SKILL.md`, the placeholder under "Claim notification (pre-notification) — check this first" → "Worked practice notes" was replaced with the same content in both files, based on practice notes from a completed notification:

- New "Worked example: a 12-month period of account ending 30 June". Generic for agency owners, with no company names or identifiers. Covers the window, the claim-history test and the consequences of missing the window.
- New ten-step "Claim notification checklist": dates and the 1 April 2027 change; senior contact; agents; checking the signed-in Government Gateway business and UTR; form fields in order; fields the form did not ask for; consistency of the overview; final review; saving evidence; and submitting the AIF before the CT600 and CT600L.
- Reiterates that the skill only prepares answers for the user to submit themselves and never submits anything to HMRC.
- Sources rechecked on 29 December 2026: gov.uk notification guidance, CIRD183000, CIRD181000, CIRD182000, gov.uk Additional Information Form guidance, gov.uk making-a-claim guidance, gov.uk CT600L guidance, and the Budget 2026 policy paper "R&D Tax Reliefs – improving the customer experience".

Labelled as practice notes because the HMRC pages checked do not state them:

- The exact order of the notification form screens, the email-consent and postal alternative, the check-your-answers and submit buttons, the absence of a visible character limit, and the fields not asked for. Some similar fields are described for the AIF in CIRD182000.
- The form displaying the signed-in business's UTR, SMS codes at sign-in, and the service being free.
- Using a specific person's contact details rather than a generic inbox. HMRC asks for the officer's name, role, telephone and email.
- The confirmation on screen, and the confirmation email not containing the answers. HMRC does say to save a copy before submitting because the form cannot be accessed afterwards, and that the email gives a reference number.
- The specific claim-pack records and screenshots to keep.
- Whether an earlier claim must have been made on time for the look-back exemption, and the statement that there is no reasonable-excuse route for a late notification. Written with qualifications.
- Using commit history to limit the overview, and keeping the notification and the AIF consistent. CIRD183000 and the AIF guidance do tie each form to its period.

Conflict flagged for the adviser: in the CFO's example, the owner answered No to the agent question because the accountant only prepared the return. The gov.uk notification guidance includes any agent who completed the Company Tax Return among the agents to list.

Left out as specific to the original company: the company and contact details, the exact submission date, and the accountant's request to accrue a connected-company fee.

## Peer-review fixes (29 December 2026)

Applied after checking each point against the cited primary sources. Fixes apply to both the Claude and Grok Bot versions, except item 5, which applies only to the Claude version. No review item was rejected.

1. **Test Case 10:** changed the proof of concept to an unpaid one in July 2025, done at the agency's own risk before an August 2025 statement of work. Added what to do with a commissioned, paid proof of concept and with earlier-period costs ([CIRD161000](https://www.gov.uk/hmrc-internal-manuals/corporate-intangibles-research-and-development-manual/cird161000)).
2. **Filing the claim within the notification window:** aligned "The consequence" and the worked example with [CIRD183000](https://www.gov.uk/hmrc-internal-manuals/corporate-intangibles-research-and-development-manual/cird183000). The statutory bar applies to claims made after the notification period. Kept the caveat that the public GOV.UK page lists the early-filing route only for previous claimants.
3. **Contracted-out test:** replaced the old awareness wording in "Contractors" and "Work the company does for someone else" with the CTA09/S1133(2) "intended or contemplated" test, and added cross-references to irrelievable clients and group elections ([CIRD161000](https://www.gov.uk/hmrc-internal-manuals/corporate-intangibles-research-and-development-manual/cird161000); [CTA09/S1142](https://www.legislation.gov.uk/ukpga/2009/4/section/1142)). Corrected a cross-reference to the heading "Work the company does for someone else".
4. **Software licences:** the agency software section now says that software used for qualifying indirect activities can qualify, unlike data and cloud costs ([CIRD134000](https://www.gov.uk/hmrc-internal-manuals/corporate-intangibles-research-and-development-manual/cird134000); [CIRD135000](https://www.gov.uk/hmrc-internal-manuals/corporate-intangibles-research-and-development-manual/cird135000)). CIRD134000 also uses the phrase "directly in R&D", in a paragraph that includes routine HR software work related to R&D staff, so the new wording spells out what is included. Added an adviser flag for hybrid AI plans that combine seats and tokens.
5. **Claude-only Xero connection instructions:** removed the Grok Bot plugin link and Grok Bot catalogue claim from the Claude version, and aligned its Xero sections 2 and 7.3. The Grok Bot version keeps its plugin link.
6. **Agency AI red flags:** added standard RAG, routine fine-tuning and standard agent frameworks; checking the competent professional's relevant expertise; and ordinary LLM variability or messy advertising data. Added a competent-professional and baseline check to Test Case 9 ([CIRD81910](https://www.gov.uk/hmrc-internal-manuals/corporate-intangibles-research-and-development-manual/cird81910); [CIRD81960](https://www.gov.uk/hmrc-internal-manuals/corporate-intangibles-research-and-development-manual/cird81960)).
7. **Contractual chains:** added a warning to check the ultimate customer, not only an overseas intermediary ([CIRD162000](https://www.gov.uk/hmrc-internal-manuals/corporate-intangibles-research-and-development-manual/cird162000), example 5).
8. **Advance assurance:** added an optional advance assurance section, including the targeted pilot running until May 2027, and a cross-reference in the risk checklist ([HMRC advance assurance](https://www.gov.uk/guidance/research-and-development-tax-relief-advance-assurance)).
9. **Administrative easement:** stated both required conditions in the top notification section and the worked example ([CIRD183000](https://www.gov.uk/hmrc-internal-manuals/corporate-intangibles-research-and-development-manual/cird183000)).
10. **Cross-references:** changed three stale "above" references in the costs section to "below".
11. **Xero scopes:** added optional `payroll.settings.read` and noted that the Accounting Reports API has no Account Transactions endpoint ([Xero scopes](https://developer.xero.com/documentation/oauth2/scopes); [Xero Reports](https://developer.xero.com/documentation/api/accounting/reports)).
12. **Freshness and Additional Information Form:** distinguished the 13 December 2026 base check from the 29 December 2026 additions and review checks, and noted the planned Additional Information Form simplification from autumn 2027 ([Budget 2026 policy paper](https://www.gov.uk/government/publications/research-and-development-rd-tax-reliefs-improving-the-customer-experience/research-and-development-rd-tax-reliefs-improving-the-customer-experience)).

Added the review sources to both skills and created the repository README.

For publication in the public repository: personal names and the name of a private working-notes file were replaced with generic wording.

## Final review fixes (Codex and Gemini, 29 December 2026)

- Renamed the heading "Worked practice notes" to "Worked practice notes" in both skills.
- ERIS grace rule: added that the earlier SME or ERIS claim must have been valid and on expenditure incurred on or after 1 April 2023 (gov.uk merged scheme page).
- Xero scopes note: a scope without `.read` usually allows changes, except connection scopes such as `offline_access`.
- Files published at the paths given in README.md. Working notes, backups and research are not published.
