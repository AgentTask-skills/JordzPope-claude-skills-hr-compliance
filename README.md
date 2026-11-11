# Staying compliant: 20 free Claude skills for HR compliance

![Staying compliant](assets/playbook.png)

For HR managers, HR advisers and people operations teams who keep their organisation on the right
side of employment law, in the UK, the US, or both. The skills draft and check the documents that
compliance runs on: the register of what applies to you, the year's calendar of deadlines, the
work eligibility audit, minimum wage and working hours checks, the handbook review, the retention
schedule, and the pack you want ready when an inspector calls. Free and open source.

**The one rule:** Claude drafts and checks the paperwork against the rules. A person confirms the law and makes every call about an employee.

## One skill, two rule sets

Every skill works in the UK and the US. It asks where your people work first, then uses the rule
file for that country inside its folder:

- `rules/uk.md`: England, Scotland and Wales (Northern Ireland differs on several points, and the skills say where), with GOV.UK, Acas, HMRC, the Home Office, the ICO and HSE as sources.
- `rules/us.md`: federal law plus the states that most often catch employers out, with the DOL, EEOC, USCIS, IRS, OSHA and state labor departments as sources.

If you have people in both countries, a skill gives you separate UK and US sections. Output comes
in the right spelling and terms for each.

The rule files are current to November 2026. Laws, rates and thresholds change, so every skill
tells you which official source to check before you rely on a figure.

## What's inside

20 skills in 5 stages, in the order the work happens. Each skill drafts one document and checks
one you already have.

<!-- skills-table:start -->

### 01 · Know what applies

| # | Skill | What it produces | Upload file |
| --- | --- | --- | --- |
| 01 | [Compliance Obligations Register](skills/compliance-obligations-register/SKILL.md) | Every employment rule that applies to you, by site and headcount, each with an owner. | [compliance-obligations-register.zip](dist/compliance-obligations-register.zip) |
| 02 | [Headcount Threshold Check](skills/headcount-threshold-check/SKILL.md) | Which duties switch on as you grow, and which ones you've already passed. | [headcount-threshold-check.zip](dist/headcount-threshold-check.zip) |
| 03 | [Compliance Calendar](skills/compliance-calendar/SKILL.md) | The year's dated deadlines: filings, reports, pay changes, renewals and reviews. | [compliance-calendar.zip](dist/compliance-calendar.zip) |
| 04 | [Law Change Briefing](skills/law-change-briefing/SKILL.md) | A new law turned into what changes, for whom, by when, and who does the work. | [law-change-briefing.zip](dist/law-change-briefing.zip) |

### 02 · Hire and contract right

| # | Skill | What it produces | Upload file |
| --- | --- | --- | --- |
| 05 | [Work Eligibility Audit](skills/work-eligibility-audit/SKILL.md) | Checks work eligibility records for gaps and fixes them before an inspector finds them. | [work-eligibility-audit.zip](dist/work-eligibility-audit.zip) |
| 06 | [Worker Status Check](skills/worker-status-check/SKILL.md) | Employee or contractor: tests the arrangement against the rules and records the reasoning. | [worker-status-check.zip](dist/worker-status-check.zip) |
| 07 | [Offer and Contract Check](skills/offer-and-contract-check/SKILL.md) | Checks offers and contracts for the terms the law requires and the ones it rules out. | [offer-and-contract-check.zip](dist/offer-and-contract-check.zip) |
| 08 | [Onboarding Compliance Checklist](skills/onboarding-compliance-checklist/SKILL.md) | Every check, form, notice and record a new starter needs in week one, by site. | [onboarding-compliance-checklist.zip](dist/onboarding-compliance-checklist.zip) |

### 03 · Pay people right

| # | Skill | What it produces | Upload file |
| --- | --- | --- | --- |
| 09 | [Minimum Wage Check](skills/minimum-wage-check/SKILL.md) | Tests pay against the right minimum after deductions, unpaid time and pay changes. | [minimum-wage-check.zip](dist/minimum-wage-check.zip) |
| 10 | [Working Hours Review](skills/working-hours-review/SKILL.md) | Hours, breaks and overtime checked against the rules, role by role. | [working-hours-review.zip](dist/working-hours-review.zip) |
| 11 | [Leave Entitlement Check](skills/leave-entitlement-check/SKILL.md) | Holiday, sick and family leave checked against the law for each type of worker. | [leave-entitlement-check.zip](dist/leave-entitlement-check.zip) |
| 12 | [Pay Gap Review](skills/pay-gap-review/SKILL.md) | Pay gap figures and the reporting that goes with them, in aggregate, with the actions. | [pay-gap-review.zip](dist/pay-gap-review.zip) |

### 04 · Policies and training

| # | Skill | What it produces | Upload file |
| --- | --- | --- | --- |
| 13 | [Handbook Policy Review](skills/handbook-policy-review/SKILL.md) | Checks each policy against current law and what actually happens, and lists what's missing. | [handbook-policy-review.zip](dist/handbook-policy-review.zip) |
| 14 | [Policy Change Notice](skills/policy-change-notice/SKILL.md) | Tells staff what changed, why, from when, and how they confirm they've read it. | [policy-change-notice.zip](dist/policy-change-notice.zip) |
| 15 | [Mandatory Training Matrix](skills/mandatory-training-matrix/SKILL.md) | Who must be trained on what, how often, by law and by role, with the gaps. | [mandatory-training-matrix.zip](dist/mandatory-training-matrix.zip) |
| 16 | [Employee Privacy Notice](skills/employee-privacy-notice/SKILL.md) | What you collect about staff, why, who sees it and how long you keep it, in plain words. | [employee-privacy-notice.zip](dist/employee-privacy-notice.zip) |

### 05 · Keep records, prove it

| # | Skill | What it produces | Upload file |
| --- | --- | --- | --- |
| 17 | [Record Retention Schedule](skills/record-retention-schedule/SKILL.md) | What to keep, for how long, where, and when to delete it, by record type. | [record-retention-schedule.zip](dist/record-retention-schedule.zip) |
| 18 | [Records Request Response](skills/records-request-response/SKILL.md) | A complete, on-time reply when an employee asks for their file or their data. | [records-request-response.zip](dist/records-request-response.zip) |
| 19 | [Inspection Readiness Pack](skills/inspection-readiness-pack/SKILL.md) | What to have ready, and who does what, when an inspector or agency calls. | [inspection-readiness-pack.zip](dist/inspection-readiness-pack.zip) |
| 20 | [Compliance Audit Report](skills/compliance-audit-report/SKILL.md) | Audit findings rated by risk, with owners and dates, written for leadership. | [compliance-audit-report.zip](dist/compliance-audit-report.zip) |
<!-- skills-table:end -->

## Install

### Claude.ai or the Claude desktop app (Pro, Max, Team or Enterprise plans)

1. In **Settings › Capabilities**, turn on **Code execution and file creation**. Skills need it.
2. Download **[`hr-compliance-all-in-one.zip`](dist/hr-compliance-all-in-one.zip)** for every skill in one upload, or pick single skills from the table above.
3. In **Settings › Capabilities › Skills**, choose **Upload skill** and pick the zip. Upload either the all-in-one zip or single skills; uploading both gives Claude two copies of each skill.
4. Start a new chat and ask for the document, for example: *"Build our compliance calendar for next year. We have a factory in the UK and a warehouse in Ohio."* Claude picks up the skill from your request.

Claude's settings get reorganised from time to time. If the menu names differ, search your settings for "Skills".

### Team and Enterprise admins

Upload the zips once in your organisation's settings under **Skills** and they appear for everyone in the workspace.

### Claude Code

```bash
git clone https://github.com/JordzPope/claude-skills-hr-compliance.git
cp -R claude-skills-hr-compliance/skills/* ~/.claude/skills/
```

Copy into a project's `.claude/skills/` folder instead to share them with everyone on that project.

## Try it on Quellbrook Foods first

Every skill comes with two sample inputs from Quellbrook Foods, a 700-person food maker with a UK factory and head office, a US warehouse and remote US sales staff (fictional): one UK example and one US example, each with problems planted in it. Install a skill, open a new chat and say *"try it"*: Claude asks which example you want, reads it, runs its checks and lists what it finds. Compare its list with [`sample-data/answer-key.md`](sample-data/answer-key.md) before any real data goes near it. More about the company in [`sample-data/README.md`](sample-data/README.md).

## Using these with employee data

- Check your organisation's AI policy before you add anything about a real person.
- Work with roles, made-up labels (A, B, C) and anonymised pay data. Never paste real names, employee or payroll numbers, passports, visas, National Insurance or Social Security numbers, dates of birth, medical information or bank details. Every skill stops and asks you to remove them if they turn up.
- The skills audit records and processes. They never decide anyone's immigration status, employment status or pay; a person does, with advice where it's needed.
- Every skill drafts. You read and correct the draft before it reaches an employee, a manager or a regulator.
- None of this is legal advice. Take advice from employment counsel on anything contentious, and straight away if an inspection or a claim is live.

## Feedback

Found a skill that gets something wrong, or a rule that's changed? Open an issue on this repo or message me on [LinkedIn](https://www.linkedin.com/in/vaticanbusiness/).

## About

Made by [Jordan Pope](https://www.linkedin.com/in/vaticanbusiness/). Pack 04 in a free series of Claude skills for HR and L&D teams. Earlier packs: [HR business partners](https://github.com/JordzPope/claude-skills-hr-business-partners), [training that sticks](https://github.com/JordzPope/claude-skills-training-that-sticks) and [hiring interviews](https://github.com/JordzPope/claude-skills-hiring-interviews).

Not affiliated with or endorsed by Anthropic. Claude is a trademark of Anthropic.

## Licence

[MIT](LICENSE). Use the skills, change them and share them.
