---
name: hiring-watch
description: Run a weekly hiring watch as a sales trigger. Each week find the employers that are hiring for the roles or technologies the user sells into, drop the ones already reported in earlier runs and the user's exclusions, flag the ones whose hiring pace jumped, list the roles that closed, and turn the new employers into decision makers with emails. Uses `b2bsearch--hiring-companies-finder` (postedLimit week or postedLimitDate), `b2bsearch--linkedin-job-search-api` (timeRange 7d or datePostedAfter, descriptionSearch for a technology, status expired) and `b2bsearch--domain-to-decision-makers`. Use for "set up a weekly hiring watch", "every Monday tell me which new companies are hiring SDRs", "alert me when target accounts post DevOps roles", "new companies hiring this week that we have not seen yet", "rerun last week's hiring search".
---

# Hiring watch

The trigger is change: a company that was not hiring for the role and now is, or one
whose pace jumped. The watch keeps a record of what it already reported, so each week
shows only what is new and nobody is paid for twice.

## Set up once, with the user

1. The signal: role titles, optionally a technology in the description, countries,
   employer size, levels. This is the watch spec.
2. Preview it once (`previewOnly: true`, free). A weekly watch that returns thousands of
   employers is a market, not a trigger: narrow it until a week fits in one read.
3. Exclusions: domains of customers, competitors, open deals and the user's own company.
4. Who to reach: `roles`, `titleKeywords` for the function the user sells to (`sales`,
   `engineering`), 2 or 3 people per company.
5. The weekly spend cap: `maxCompanies` or `limit`, and `maxPerCompany`.
6. Where the record lives. With file access, a file in the workspace such as
   `hiring-watch/<name>.json`: the spec, the exclusions, the dataset ids of every run,
   and per employer `companyId`, `companyDomain`, first seen, last `jobs30d`. Without
   file access, give the user the dataset ids after each run; `get-dataset-items` reads
   them back.

## Each run

1. Find this week's employers.
   - Role signal: `b2bsearch--hiring-companies-finder` with the spec's `jobTitles` and
     `locations`, `postedLimit: "week"`, `excludeAgencies` left on, `maxCompanies` set,
     `decisionMakers` off.
   - Technology signal: `b2bsearch--linkedin-job-search-api` with `titleSearch`,
     `descriptionSearch`, a country in `locationSearch`, `timeRange: "7d"`,
     `removeAgency: true`, `employerHiring: true`, `compact: true`; group the rows by
     `companyDomain`.

   Let the window overlap the previous run rather than start exactly at it. The database
   is reloaded after each data update and recent postings may not be loaded yet, so a
   strict "since last run" boundary can miss late arrivals. The dedupe below removes the
   overlap. If the gap since the last run is longer than a week, use `postedLimitDate` /
   `datePostedAfter` set a few days before the previous run's `_input.dataAsOf`.
2. Dedupe against the record (or earlier datasets read with `get-dataset-items` and
   `fields` such as `companyId,companyDomain,jobs30d`). Postings dedupe on `jobId`,
   employers on `companyId` or `companyDomain`. Sort this week's employers into:
   - new: never reported, not excluded. This is the trigger list;
   - pace up: seen before, `jobs30d` now clearly above the recorded value. Worth a second
     touch;
   - unchanged: seen before, nothing new. Leave out of the report.
3. People for the new employers only: `b2bsearch--domain-to-decision-makers` with their
   domains, the spec's `roles` and `titleKeywords`, `maxPerCompany` 2 or 3. A request tool
   takes up to 10 domains; a longer list goes through `call-actor` (see hiring-playbook,
   "Request or run"). Each row
   carries `email` and `emailType` when an address reaches the person today.
   `decisionMakers: true` on step 1 also works when emails are not needed, but it bills
   the same people again every week their employer shows up.
4. Optional, closed roles: `b2bsearch--linkedin-job-search-api` with
   `organizationSlugFilter` set to the watched employers' domains (up to 100),
   `status: "expired"`, `expiredAfter` set to the previous run's date and
   `timeRange: "6m"`. A closed role is a reason to stop outreach about that role.
5. Update the record: new employers with first-seen date, current `jobs30d` for every
   employer seen, this run's dataset ids and `_input.dataAsOf`.

## The report

- New employers: name, domain, size, industry, the titles matched (`titles`,
  `matchingJobs`, `lastPostedAt`), the pace (`openJobs`, `jobs7d`, `jobs30d`), then the 2
  or 3 people with title and email labelled work or personal.
- Employers whose pace went up, with last week's and this week's `jobs30d`.
- Roles that closed, if step 4 ran.
- Counts, what came back free and why, the price charged, the data date, the dataset ids.

Rough cost on the Free plan: 100 employers at $2.40 per 1,000 is $0.24; 50 new employers
times 3 people is 150 people at $3.20 per 1,000, $0.48. That is about $0.72 a week without
emails. With an email on every person it adds 150 at $4.80 per 1,000, $0.72, so at most
$1.44 a week; people without an email add nothing, and `includeEmails: false` drops that
part. The tool descriptions' prices apply if they differ.

## Running it without a chat

Save the step 1 input as a task in Apify Console and schedule it weekly; the agent then
reads the latest dataset and does steps 2 to 5 when asked to "run the hiring watch".

## Rules

- A new posting shows a role is open, not that a budget exists for the user's product.
  Write the outreach around the company's hiring, not around the posting as proof of
  need.
- Never contact people because they applied to or were hired into a role; the watch is
  about employers. B2B only.

<!-- actor-links:start -->
## Actor pages

- [Companies Hiring Now](https://apify.com/b2bsearch/hiring-companies-finder)
- [LinkedIn Jobs Database API](https://apify.com/b2bsearch/linkedin-job-search-api)
- [LinkedIn Decision Maker Email Finder by Domain](https://apify.com/b2bsearch/domain-to-decision-makers)
<!-- actor-links:end -->
