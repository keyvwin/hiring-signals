---
name: job-postings-search
description: Search job postings with `b2bsearch--linkedin-job-search-api`. Boolean title search, the technologies and tools mentioned in the description, exclusions, exact employers and employer size, industry, seniority, salary floor, applicant ceiling, years of experience, recruiter-only and expired postings, plus the employer's hiring pace and decision makers on request. previewOnly returns a free count with a breakdown by country, seniority, employment type, industry, top employers, titles and cities. `b2bsearch--linkedin-jobs-scraper` returns the same job rows by title, location and company for less when no description search or exclusions are needed. Use for "how many React jobs in Berlin", "postings that mention Snowflake", "which companies ask for HubSpot experience", "senior roles paying over 150k with few applicants", "what roles did this competitor close this month".
---

# Job postings search

## Which job tool

| Need | Tool | Price per 1,000 jobs (Free and Starter / Scale / Business and up) |
|---|---|---|
| Description search, exclusions, exact employers, employer size, salary floor, applicants, experience, expired postings | `b2bsearch--linkedin-job-search-api` | $1.60 / $1.40 / $1.20 |
| Title, location and company only | `b2bsearch--linkedin-jobs-scraper` | $0.80 / $0.70 / $0.60 |

On both: the employer's hiring pace is free, decision makers cost $3.20 per 1,000 people
found on every plan, the recruiter's full profile $3.20 per 1,000 jobs that carry one. The
tool description's price applies if it differs. Searches that match nothing, refused inputs and postings
skipped by the size bound are free.

## Size it first

Run `previewOnly: true`: the number of matching postings and the breakdown by country,
seniority, employment type, industry, top employers, titles and cities. No rows, no
charge. For "how many" and "how is the market split" questions this is the whole answer.

Then run for rows with `limit` (default 100; 0 means up to 10,000). `limit` is the spend
cap. On the scraper the same cap is `maxItems`.

A search needs `titleSearch` plus a country in `locationSearch`, or an employer list in
`organizationSlugFilter` (an employer list alone is a complete search). A title alone, a
city alone or an employer name alone is refused.

## `b2bsearch--linkedin-job-search-api` inputs

Title:

- `titleSearch`: one query per line, whole words, any case, up to 10. A line may use
  `AND`, `OR`, `NOT`, `"exact phrase"` and parentheses:
  `(backend OR platform) engineer NOT intern`. Prefix matching (`soft:*`) is refused.
- `titleExclusionSearch`: words or phrases the title must not contain, up to 10.

Technologies and tools in the description:

- Put the role in `titleSearch` and the technology in `descriptionSearch` (`kubernetes`,
  `SAP`, `HubSpot`; any line matches; up to 10). `descriptionExclusionSearch` works only
  together with it.
- It needs a narrow cut: an employer in `organizationSlugFilter`, or a country with
  `timeRange` of at most `30d`. At most 500 texts are read per request; a wider cut is
  refused before anything is charged, and the error gives the number of postings it would
  have to read. Narrow the title, country or window and run again.
- Allow 15 to 30 seconds per request on a 30-day window; seconds with an employer list.
- A short common word also matches ordinary prose. Prefer a phrase or a product name
  (`"react native"`, `snowflake`) and keep the title narrow.

Location and employers:

- `locationSearch`: countries by name or code (`United States`, `gb`, `UK`), US states,
  cities; up to 60. `locationExclusionSearch`: whole countries only.
- `organizationSlugFilter` / `organizationSlugExclusionFilter`: exact employers as page
  slug, company page URL, website domain (`stripe.com`) or numeric id; up to 100.
  `organizationSearch`: part of the name (`Google` matches Google Cloud); up to 20.
- `organizationEmployeesGte` / `organizationEmployeesLte`, `organizationSizeFilter`
  (`1`, `2-10`, `11-50`, `51-200`, `201-500`, `501-1000`, `1001-5000`, `5001-10000`,
  `10001+`): postings at employers outside the bounds or with no headcount on record are
  skipped free. The preview counts before this bound, so the run returns fewer rows than
  the preview said.
- `removeAgency: true` drops staffing firms and job boards. It is off by default here;
  turn it on for any sales use.
- `industryFilter` / `industryExclusionFilter`: names or numeric ids, up to 30 each.

Level, pay, applicants:

- `seniorityFilter`: `Internship`, `Entry level`, `Associate`, `Mid-Senior level`,
  `Director`, `Executive`, `Not Applicable`.
- `employmentTypeFilter`: `FULL_TIME`, `PART_TIME`, `CONTRACTOR`, `TEMPORARY`, `INTERN`,
  `VOLUNTEER`, `OTHER`.
- `hasSalary: true`: only postings that state a salary (about one in seven overall).
  `salaryMin` with `salaryCurrency` (default `USD`): yearly floor in the posting's own
  currency; postings without a salary never match.
- `maxApplicants`: `25` to `200` in steps of 25. `25` ("Under 25") is the closest answer
  to "few applicants".
- `aiExperienceLevelFilter`: `0-2`, `2-5`, `5-10`, `10+` years, as the posting states
  it; about one posting in five states one.
- `recruiterOnly: true`: postings that name the recruiter or hiring manager (about one in
  nine). `recruiter`: `card` (default, free), `profile` (paid), `none`.

Time and status:

- `timeRange`: `24h`, `7d` (default), `30d`, `90d`, `6m` (all 180 days).
  `datePostedAfter` takes a date; with both, the later bound wins.
- `status`: `active` (default), `expired`, `any`. `expired` with `expiredAfter` is the
  list of postings closed since a date; widen `timeRange` (for example `6m`) so older
  postings that closed recently are included.

Not in this data: remote or hybrid, Easy Apply, visa sponsorship, posting language. A run
that sets such a field stops before any charge and names it; do not retry with it. A
`titleSearch` for `remote` finds only postings that say so in the title.

## `b2bsearch--linkedin-jobs-scraper` inputs

`jobTitles` (boolean as above), `locations`, `company` (page URL, slug, domain, id or a
name, matched as part of the name; up to 100), `maxItems`, `postedLimit` (`any`, `1h`,
`24h`, `week`, `month`, `3months`, `6months`) or `postedLimitDate`, `experienceLevel`
(`internship`, `entry`, `associate`, `mid-senior`, `director`, `executive`,
`not-applicable`), `employmentType`, `industryIds`, `salary` ranges per year (`100k+`,
`60k-80k`) with `salaryCurrency`, `salaryOnly`, `under10Applicants` (the lowest bucket,
fewer than 25), `excludeAgencies` (off by default), `previewOnly`, `compact`,
`descriptionType` (default `both`). The same `employerHiring` and `decisionMakers` add-ons.

## Rows

- A job row: `jobId`, `url`, `title`, `postedAt`, `isOpen`, `companyName`,
  `companyDomain`, `companyIndustry`, `companyEmployeeCount`, `companyCountryCode`,
  `locationText`, `seniorityLevel`, `employmentTypeName`, `salaryText`,
  `applicantRange`, `recruiterName`, `recruiterUrl`, `description`. Expired postings
  carry `isOpen: false` and `closedAt`.
- `employerHiring: true` (free) adds `employerOpenJobs`, `employerJobs7d`,
  `employerJobs30d`, `employerJobs90d`, `employerLastPostedAt`, `employerTopTitles30d`:
  a company scaling a team versus one that posted once.
- `decisionMakers: true` adds, after each job, the employer's founders, C-level, VPs and
  directors as `_type: decision_maker` rows (each employer once per run), with
  `forJobId` and `forJobTitle`. `decisionMakerRoles`, `decisionMakersPerCompany`
  (default 3, maximum 25) and `decisionMakerTitleKeywords` as in companies-hiring-now. For
  emails, pass the `companyDomain` values to `b2bsearch--domain-to-decision-makers`
  (up to 10 domains in one request; longer lists through `call-actor`, see
  companies-hiring-now).
- `decisionMakersByFunction: true` (on `b2bsearch--linkedin-job-search-api`) keeps the
  leaders of the job's own department instead, read from the posting's title: a sales
  posting brings the CRO and the VP of sales, an engineering posting the CTO and the
  engineering heads. Each row says the department in `matchedFunction`. Your own
  `decisionMakerTitleKeywords` win. Prefer it when the user will write to them about that
  role.
- `recruiters: true` (on `b2bsearch--linkedin-job-search-api`) adds the recruiters and
  talent partners on the employer's own staff as separate rows (`_type: recruiter`),
  `recruitersPerCompany` default 3, maximum 25, each employer once per run. The posting
  itself names a recruiter on about one row in nine; this finds them at the others.
  Both bill like decision makers, $3.20 per 1,000 people found.
- Each job row of `b2bsearch--linkedin-job-search-api` also carries the employer card,
  free: `companyWebsite`, `companyFounded`, `companyCity`, `companyRegion`,
  `companyDescription`, `fundingStage`, `lastFundingDate`, `lastFundingAmountUsd`.
  "Hiring and recently funded" is a filter on the rows, not a second lookup.
- `compact: true` cuts the description to 300 characters; `descriptionType: "none"`
  drops it. Same price.
- Each posting is one row with its own `jobId`, charged once per run even when it
  matches several lines. An employer posting the same role in several cities has several
  postings; group on `title` plus `companyDomain` for one row per role, and on
  `companyDomain` for one row per employer.

## Rules

- Report `_input.dataAsOf`; recent hours may not be loaded yet.
- Salary and required experience are stated on a minority of postings: say how many rows
  carried the field before drawing a conclusion from it.
- B2B research only. Not for finding a job to apply to.

<!-- actor-links:start -->
## Actor pages

- [LinkedIn Jobs Database API](https://apify.com/b2bsearch/linkedin-job-search-api)
- [LinkedIn Jobs Scraper](https://apify.com/b2bsearch/linkedin-jobs-scraper)
- [LinkedIn Decision Maker Email Finder by Domain](https://apify.com/b2bsearch/domain-to-decision-makers)
<!-- actor-links:end -->
