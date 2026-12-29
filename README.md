# R&D tax claim skill for agencies

## Why this exists

Many marketing, paid-media and digital agencies are building AI software and AI workflows. Some of that work may be research and development (R&D) for UK Corporation Tax purposes, particularly where the agency is trying to solve a technological problem that experts in the field could not readily resolve. Agencies that assume R&D relief is only for software companies may be leaving money on the table. Others risk overclaiming, because connecting off-the-shelf AI tools and using them for clients is usually routine work.

This skill helps an agency owner work with their accountant or tax adviser to tell the difference and prepare a draft working pack for a UK R&D tax relief claim.

> **Check the claim notification deadline first.** If your company is claiming for the first time, or its last claim was more than 3 years before the end of the notification period, you normally need to notify HMRC in advance. The window opens on the first day of the period of account and closes **6 months after that period ends**, well before the claim itself is due. **Missing a required notification can make the claim invalid.** See [Claim notification links](#claim-notification-links) below.

## What you can get back

Only qualifying costs of qualifying R&D count. For accounting periods beginning on or after 1 April 2024, there are two main schemes. You cannot claim both on the same cost. Earlier periods fall under the legacy SME and RDEC schemes, which the skill also covers.

- **Merged R&D expenditure credit (RDEC):** a **20% taxable credit** on qualifying spend. After tax, the net effect is:
  - **15% of qualifying spend** for a company taxed at the 25% main rate of Corporation Tax.
  - **16.2% of qualifying spend** for a company at the 19% small profits rate, or a loss-making company, after tax or notional tax.
  - Companies in the marginal relief band need a separate calculation.
- **Enhanced R&D intensive support (ERIS):** for **loss-making, R&D-intensive small and medium-sized enterprises (SMEs)**, generally where relevant R&D expenditure is at least 30% of total relevant expenditure. It gives an **86% additional deduction**, making enhanced expenditure 186% of qualifying spend. The company can give up losses in return for a **14.5% tax credit** on the amount given up. This credit is not taxable.

The benefit may reduce your Corporation Tax or be paid to you. Merged RDEC is first used against Corporation Tax due for the period. The PAYE cap and other liabilities can also limit any payment.

### Illustrative example only

These are hypothetical figures using round starting numbers, not an estimate for a real agency. Each row shows an alternative treatment of the same **£100,000 of qualifying expenditure**.

| Scheme and situation | Calculation | Illustrative result |
|---|---|---|
| Merged RDEC, profitable company taxed at 25% | Gross credit: £100,000 × 20% = £20,000. Tax: £20,000 × 25% = £5,000 | **£15,000** net reduction in Corporation Tax |
| Merged RDEC, small profits or loss-making company, 19% | Gross credit: £100,000 × 20% = £20,000. Tax or notional tax: £20,000 × 19% = £3,800 | **£16,200** after tax or notional tax |
| ERIS, eligible loss-making R&D-intensive SME | Additional deduction: £100,000 × 86% = £86,000. Enhanced expenditure: £100,000 × 186% = £186,000. Credit: £186,000 × 14.5% | **£26,970** payable credit |

The 25% row assumes the whole credit is set against Corporation Tax and marginal relief does not apply. For a loss-making company under merged RDEC, the £3,800 notional-tax amount is not cash now; it can be carried forward against future Corporation Tax. The ERIS row assumes the company has enough unrelieved loss to give up the full enhanced expenditure. All rows assume the result is within the PAYE cap, with nothing brought forward and no other liabilities to settle.

## Claim notification links

- **Submit the form:** [HMRC claim notification form](https://www.tax.service.gov.uk/submissions/new-form/notify-hmrc-about-research-and-development-tax-claim)
- **Check whether you need to notify:** [Tell HMRC you want to claim Research and Development (R&D) tax relief (GOV.UK)](https://www.gov.uk/guidance/tell-hmrc-that-youre-planning-to-claim-research-and-development-rd-tax-relief)

The agency owner, another company representative, or their authorised agent submits the notification themselves. **The skill never submits it.** Save a copy of your answers before submitting, because the form cannot be reopened afterwards, and keep HMRC's reference number.

HMRC's guidance says claims made on or after 1 April 2027 will no longer need a claim notification. This was announced as a Finance Bill change, so check its status with your adviser rather than letting an open notification window close.

If you go ahead with a claim, submit the [Additional Information Form](https://www.gov.uk/guidance/submit-detailed-information-before-you-claim-research-and-development-rd-tax-relief) before the Company Tax Return that includes the claim. HMRC plans to simplify the Additional Information Form from autumn 2027.

## What the skill does

1. Checks the claim notification requirement and deadline first, and works out which scheme may apply.
2. Asks about each project to separate potential R&D from routine AI adoption, prompt work, integrations and client delivery.
3. Examines who may claim when the agency built something for a client.
4. Collects candidate costs from Xero, read-only, or from files you provide, and applies apportionment and the rules for contractors, connected parties and overseas work.
5. Calculates the potential relief with the formulas shown, drafts notification and Additional Information Form answers, and reviews risks and missing records.

You receive a Markdown working pack, `RD_working_pack_<company>_<period-end>.md`, containing:

- a draft banner, the scheme decision, and the notification and claim deadlines
- each project assessed as qualifying, qualifying in part, or excluded
- a cost breakdown showing what came from Xero, what you supplied and what is missing
- the calculation, with ERIS and merged RDEC side by side where both are possible
- draft Additional Information Form content, marked as a draft
- risk flags, records to keep, questions for your adviser and the points your adviser must sign off

## Who it's for

Owners of UK marketing, paid-media and digital agencies that build AI software and workflows, either for themselves or for clients, and the accountants and tax advisers who review their claims.

## Installation

Both versions are self-contained single files. Download this repository, then run the commands below from its root folder.

### Claude: single file

**Claude Code:** copy the file into your personal skills folder. The folder name matches the `name` field at the top of the skill.

```bash
mkdir -p ~/.claude/skills/rd-tax-claim
cp claude/rd-tax-claim-agency/SKILL.md ~/.claude/skills/rd-tax-claim/SKILL.md
```

For one project only, copy it to `.claude/skills/rd-tax-claim/SKILL.md` inside that project instead.

**A single conversation:** attach `claude/rd-tax-claim-agency/SKILL.md` to a Claude conversation and ask Claude to follow it.

### Claude: plugin

**Claude on the web or desktop:** package the file as a ZIP and upload it.

```bash
mkdir -p rd-skill-upload/rd-tax-claim
cp claude/rd-tax-claim-agency/SKILL.md rd-skill-upload/rd-tax-claim/SKILL.md
(cd rd-skill-upload && zip -r rd-tax-claim.zip rd-tax-claim)
```

In Claude, open **Plugins** in the sidebar (or claude.ai/plugins), choose **Add**, then **Upload plugin**, and upload `rd-skill-upload/rd-tax-claim.zip`. If your sidebar still shows **Customize**, go to **Customize > Skills**, then **+ > Create skill > Upload a skill**. Code execution and file creation must be enabled. See [Using Skills in Claude](https://support.claude.com/en/articles/12512180-using-skills-in-claude). Delete the local `rd-skill-upload` folder when you are done.

**Claude Code:** this repository does not include a plugin manifest, but you can build a local plugin from the same file:

```bash
mkdir -p ~/rd-tax-claim-agency-plugin/.claude-plugin ~/rd-tax-claim-agency-plugin/skills/rd-tax-claim
echo '{"name": "rd-tax-claim-agency", "description": "Draft UK R&D tax relief working pack for agencies"}' > ~/rd-tax-claim-agency-plugin/.claude-plugin/plugin.json
cp claude/rd-tax-claim-agency/SKILL.md ~/rd-tax-claim-agency-plugin/skills/rd-tax-claim/SKILL.md
claude --plugin-dir ~/rd-tax-claim-agency-plugin
```

See [Claude Code plugins](https://code.claude.com/docs/en/plugins/create).

### Grok Bot

Attach `grok/SKILL.md` to a conversation with your Grok Bot, or give it the link to that file in this repository, and ask:

> Save the attached file as a skill for preparing UK R&D tax claims for agencies. Keep all of its contents, including the reference sections.

For a one-off use, attach the file and ask the bot to read the whole file and follow it. To use a saved skill, ask the bot for it by name. If the bot cannot find a saved private skill, enable it for that bot in **Connect apps**, under **Private skills**. See [Grok Bot skills and routines](https://docs.grok.com/grok-bot/skills-routines-and-automations).

## Xero access

The skill only needs to **read** accounting data. It must never create, edit, approve, reconcile, pay or delete anything in Xero, or change Xero settings. Do not give the assistant a Xero password, two-step code, API key or token.

It reads the Profit and Loss, Balance Sheet, trial balance, account transactions, bills and payments, and payroll figures for staffing costs and the PAYE cap. A **Viewer** user (formerly Read Only), or a Standard user with reports access, is usually enough for the accounting reports. Payroll needs separate permissions, so it is usually better for someone with payroll access to export those reports.

There are three ways to provide the data, in order of preference:

1. **A connector that reads Xero.** In Claude, add Xero in the connector settings, or add a custom MCP server for Xero. In Grok Bot, the skill can look for a read-only plugin that reads Xero, such as Dear CFO ([add Dear CFO](https://cursor.com/grok-bot/link/v1/plugin/add?id=99585511)), or use a custom MCP server. Grant read-only scopes only. The full list is in section 7 of each skill's Xero data plan.
2. **The assistant's browser.** If the assistant has a browser, you sign in to Xero yourself. The assistant only views or exports the reports it needs.
3. **Exports you provide.** Export the reports from Xero, preferably as Excel or CSV, and upload them.

Xero's Accounting Reports API does not provide the Account Transactions report, so transaction detail may still need a browser view or an export. Xero data only gives a starting list of candidate costs. Timesheets, contracts and technical evidence have to come from you.

## Guardrails

- **Not tax advice.** The output is a draft, and the company remains responsible for its claim.
- **An adviser signs off.** Give the pack to your accountant or tax adviser before relying on it. The skill does not choose a scheme for you or promise that a project qualifies.
- **Never submits to HMRC.** It never submits a claim notification, an advance assurance application, an Additional Information Form or a Company Tax Return, and it never sends anything to HMRC, an agent or anyone else.
- **No invented information.** Missing figures are raised as questions, and uncertain points are marked for the adviser.
- **Keep company data private.** Do not commit a completed working pack or your company's records to a public repository.

## Repository layout

```text
README.md                            This file
CHANGES.md                           Record of changes
claude/rd-tax-claim-agency/SKILL.md   Claude skill, single file with all references
grok/SKILL.md                        Grok Bot skill, single file with all references
```

## Sources and freshness

Base rules were taken from GOV.UK and HMRC's Corporate Intangibles Research and Development Manual on **13 December 2026**. Agency-specific guidance, claim notification, Xero access and the post-review changes were checked on **29 December 2026**. Each skill ends with a full source list, including anything that remained unverified. Check the current rules before every claim.

- [Merged scheme and enhanced R&D intensive support](https://www.gov.uk/guidance/research-and-development-rd-tax-relief-the-merged-scheme-and-enhanced-rd-intensive-support)
- [Work out your R&D tax relief](https://www.gov.uk/guidance/work-out-your-research-and-development-tax-relief)
- [CIRD112100: merged RDEC payment steps](https://www.gov.uk/hmrc-internal-manuals/corporate-intangibles-research-and-development-manual/cird112100)
- [Corporation Tax rates](https://www.gov.uk/corporation-tax-rates)
- [Claim notification: GOV.UK guidance](https://www.gov.uk/guidance/tell-hmrc-that-youre-planning-to-claim-research-and-development-rd-tax-relief) and [CIRD183000](https://www.gov.uk/hmrc-internal-manuals/corporate-intangibles-research-and-development-manual/cird183000)
- [DSIT guidelines on the meaning of R&D](https://www.gov.uk/government/publications/guidelines-on-the-meaning-of-research-and-development-for-tax-purposes/meaning-of-research-and-development-for-tax-purposes-guidelines)
- [CIRD161000: contracted out R&D](https://www.gov.uk/hmrc-internal-manuals/corporate-intangibles-research-and-development-manual/cird161000)
- [Xero OAuth 2.0 scopes](https://developer.xero.com/documentation/oauth2/scopes)
