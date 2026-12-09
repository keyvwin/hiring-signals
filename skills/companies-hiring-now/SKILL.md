---
name: companies-hiring-now
description: List the companies hiring for a role in a country right now with `b2bsearch--hiring-companies-finder`. One row per employer, most matching postings first, with the company card (domain, industry, headcount, HQ, funding), the hiring signal (open postings, postings in the last 7, 30 and 90 days, levels and top titles) and, on request, its founders, C-level, VPs and directors. Hand the employer domains to `b2bsearch--domain-to-decision-makers` when the user needs the email of the people to contact. Use for "who is hiring SDRs in the US", "companies hiring data engineers in Germany this month", "which employers are growing a sales team", "top companies hiring nurses in the UK and who runs them", "decision makers at companies hiring account executives".
---

# Companies hiring now

Use this when the user wants a list of companies, not of jobs. When the posting text
matters (a technology in the description, a salary, the applicant count), use
job-postings-search instead.

## Employers behind a search: `b2bsearch--hiring-companies-finder`

1. Run `previewOnly: true`: how many employers and postings match, and the breakdown by
   country, seniority, industry, top employers, titles and cities. Free.
2. Run for rows with `maxCompanies` set to what the user needs (default 25; 0 means up to
   2,000). Rows come most matching postings first. `maxCompanies` is the spend cap.

Price per 1,000 employers: $2.40 on the Free and Starter plans, $2.10 on Scale, $1.80 on
Business and up, card and hiring signal included; decision makers and recruiters $3.20
per 1,000 people found on every plan. The tool description's price applies if it differs. A search that matches nothing and an employer with nobody at the chosen roles are
free rows.

Inputs:

- `jobTitles`: one query per line, up to 10; an employer with a posting matching any line
  is kept. A line may use `AND`, `OR`, `NOT`, `"exact phrase"` and parentheses:
  `("account executive" OR SDR) NOT intern`.
- `locations`: at least one country by name or two-letter code, plus US states or cities
  inside it; up to 60. Employers are counted inside a country.
- `postedLimit`: `week`, `month` (default), `3months`. `postedLimitDate` (YYYY-MM-DD)
  takes a date instead; with both, the later bound wins.
- `experienceLevel`: `internship`, `entry`, `associate`, `mid-senior`, `director`,
  `executive`, `not-applicable`. `employmentType`: `full-time`, `part-time`, `contract`,
  `internship`, `temporary`, `volunteer`, `other`. `industryIds`: names or numeric ids,
  up to 30.
- `excludeAgencies`: on by default. Leave it on: staffing firms and job boards post for
  other companies, and the company you want is the one that interviews.
- `decisionMakers: true` adds each employer's leaders as rows after it.
  `decisionMakerRoles`: `founder`, `cxo`, `vp`, `director` (default all four).
  `decisionMakersPerCompany`: default 3, maximum 25. `decisionMakerTitleKeywords`: keep
  only titles with these words (`sales`, `revenue`, `engineering`), 3 to 64 characters
  each, up to 10.
- `decisionMakersByFunction: true` keeps the leaders of the department the search is for
  instead, read from your `jobTitles` once per run (sales titles bring the CRO and VP of
  sales, engineering titles the CTO and engineering heads). Rows say the department in
  `matchedFunction`.
- `recruiters: true` adds the recruiters and talent partners on the employer's own staff
  as separate rows (`_type: recruiter`), `recruitersPerCompany` default 3, maximum 25.
  An employer with none comes back as a free `no_recruiters` row.

This tool has no employer-size filter. For a size band, either drop rows on
`companyEmployeeCount` afterwards (you pay for the rows you drop), or search postings with
`organizationEmployeesGte` / `organizationEmployeesLte` and `employerHiring: true` in
`b2bsearch--linkedin-job-search-api` (out-of-band postings are skipped free) and group the
rows by `companyDomain`.

## Reading an employer row (`_type: company`)

- Card: `companyName`, `companyDomain`, `companyIndustry`, `companyEmployeeCount`,
  `companyCountryCode`, `companyUrl`, `companyId`, and `company` with HQ, founding year
  and funding. Free flat columns beside it: `companyWebsite`, `companyFounded`,
  `companyCity`, `companyRegion`, `companyDescription`, `fundingStage`, `lastFundingDate`,
  `lastFundingAmountUsd`.
- What the search matched: `matchingJobs`, `openMatching` (still open), `firstPostedAt`,
  `lastPostedAt`, `titles` (up to five), `countries`.
- The hiring signal across all the employer's titles: `openJobs`, `jobs7d`, `jobs30d`,
  `jobs90d`, and for the last 30 days `seniorities30d`, `topTitles30d`, `countries30d`.

How to read the signal: an employer with many open roles and many posted this month is
scaling; one with a single matching posting is filling a seat. `jobs30d` well above a
third of `jobs90d` means hiring is speeding up; well below means it is slowing down.
`topTitles30d` says what else the company is building.

## Decision makers

Decision-maker and recruiter rows (`_type: decision_maker` or `recruiter`) follow their employer: `fullName`,
`jobTitle`, `seniority`, `headline`, the profile URL, `location`, `countryCode`,
`positionStartYear`, `hasWorkEmail`, `hasPersonalEmail`, `recordUpdatedAt`, `_rank`, and
the employer's `companyName` / `companyId`. They are ranked founder plus CEO first, then the
rest of the C-level, VPs, directors; assistants and chiefs of staff are removed. For
companies above roughly 5,000 employees the first rows are mostly regional and divisional
heads, and `_note` says so.

These rows carry the email only when one is on record and the Actor's contact tier is on.
When the user needs addresses, use the next tool instead of `decisionMakers`, so nobody is
paid for twice.

## Emails for the people: `b2bsearch--domain-to-decision-makers`

Two ways to run it. Look at the tool's own schema first: when it takes `method`, `path`
and `body`, it is a request tool and the split below applies. When it takes `domains`
and the other inputs directly (with `waitSecs`), it starts a run like `call-actor` does:
the run limits apply and rows are read with `get-dataset-items`.

- **The request tool** sends one HTTP request: `method: "POST"`, `path: "/"`, `body` = the
  input below. The people come back in the same response as `{ items, summary }`, with no
  run and no dataset. Up to **10 domains per request and 25 people per domain**, 250
  people at most. More than 10 domains is refused with an error and nothing is charged;
  a `maxPerCompany` above 25 is lowered to 25 without an error.
- **`call-actor`** with `actor: "b2bsearch/domain-to-decision-makers"`, the same input
  and `callOptions.maxTotalChargeUsd` starts a run: up to 500 domains and 100 people per
  company, rows in a dataset (`get-dataset-items`).

Use the request tool for a handful of employers. Use `call-actor` for a list of more than
10 domains, for more than 25 people per company, or when the user wants the dataset in
the Apify Console.

Input: `domains` (the employers' `companyDomain` values, up to 500 per run; URLs are
reduced to the domain), `roles` (`cxo`, `founder`, `vp`, `director`; default all four),
`maxPerCompany` (default 10, maximum 100; the spend cap per company, 2 or 3 is usually
enough), `titleKeywords` for the function the user sells to.

Each row: `fullName`, `jobTitle`, `seniority`, the profile URL, `location`, and `email`
with `emailType` when an address reaches the person today: `work` on the company's
domain, otherwise `personal`, never an address at a past employer. Rows are ranked like
the ones above.

Every row also carries, free, the company card read by domain (`companyIndustry`,
`companyWebsite`, `companyFounded`, `companyCity`, `companyRegion`, `companyCountry`,
`companyDescription`, `fundingStage`, `lastFundingDate`, `lastFundingAmountUsd`) and the
person's `connectionsCount`, `totalExperienceYears`, `currentTenureYears`, `experience`,
`education`, `skills` and `about`.

Price: $3.20 per 1,000 people found on every plan, plus $4.80 per 1,000 people delivered
with an email ($4.30 on Scale, $3.80 on Business and up). A person without an email
costs only the $3.20. `includeEmails: false` returns rows without emails and without the
second charge; `hasWorkEmail` and `hasPersonalEmail` still say what is on record. The tool
description's price applies if it differs. Unresolved domains and companies with nobody
at the chosen roles are free rows; a `no_decision_makers` row may suggest the company's
other domain.

## Rules

- Report `_input.dataAsOf`: the date the data runs to.
- Say which emails are work and which are personal addresses; outreach rules differ.
- A posting shows a role is open, not that a budget exists for the user's product.
- B2B only. Do not use these lists to contact candidates or to look up private people.

<!-- actor-links:start -->
## Actor pages

- [Companies Hiring Now](https://apify.com/b2bsearch/hiring-companies-finder)
- [LinkedIn Decision Maker Email Finder by Domain](https://apify.com/b2bsearch/domain-to-decision-makers)
- [LinkedIn Jobs Database API](https://apify.com/b2bsearch/linkedin-job-search-api)
<!-- actor-links:end -->
