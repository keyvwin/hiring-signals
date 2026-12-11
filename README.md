# Hiring Signals for Cursor, Claude Code and Grok Bot

<img src="assets/logo.png" width="64" height="64" alt="Hiring Signals logo">

Hiring signals as agent tools. Ask who is hiring for a role in a country right now and get
the companies hiring, each with its open job postings and hiring pace; search job postings
by title and by the technologies mentioned in job postings; get the decision makers at each
hiring company; and run a weekly hiring watch that turns new postings into sales triggers.
Under the hood it is a job postings API and job search over 50M+ postings from the last 180
days, run through your Apify account: free previews, then you pay per row.

| Tool | What it answers |
|---|---|
| `b2bsearch--hiring-companies-finder` | Who is hiring for this role in this country? Employers, most matching postings first, with the company card, open postings, postings in the last 7, 30 and 90 days, and optionally their decision makers |
| `b2bsearch--linkedin-job-search-api` | Which postings match? Boolean title search, technologies and tools in the description, exclusions, exact employers and employer size, salary, applicants, seniority, expired postings; free count and breakdown |
| `b2bsearch--linkedin-jobs-scraper` | The same job rows by title, location and company, for less, when no description search is needed |
| `b2bsearch--domain-to-decision-makers` | Who decides at these hiring companies? Founders, C-level, VPs and directors by website domain, with the email on record |

Five skills teach the agent the method: preview first, cap the spend, leave agencies out,
report only what is new. See [skills/](skills/). The tools are for B2B research and sales:
hiring as a signal about the employer, not job hunting or candidate sourcing.

<!-- recipes:start -->
## Commands and ready-made tasks

Type `/` in Cursor or Claude Code (Claude Code shows them with the plugin prefix, such as
`/hiring-signals:hiring-now`). Each command runs the free count or preview first, says the
most the run can cost, waits for your yes and then runs with a spend cap.

| Command | What it does |
|---|---|
| `/hiring-now` | Find the companies hiring for a role right now, in a country or city, or the employers whose job postings mention a technology. |
| `/hiring-to-calls` | Chain from a hiring signal to a call list. |
| `/decision-makers` | Find the decision makers at a list of companies by website domain, ranked per company (founder and CEO first, or the leaders of one function such as marketing, engineering or sales), with an email that reaches them today where one is on record. |

The `ready-made-tasks` skill holds 2 tested inputs, each a public Apify task page:


Generated from [recipes/tasks.json](https://github.com/keyvwin/b2bsearch-plugin/blob/main/recipes/tasks.json).
<!-- recipes:end -->

## Install

### Cursor

Import this repository as a plugin (**Dashboard → Plugins & MCPs → Add Marketplace →
Import from Repo**), or copy the folder to `~/.cursor/plugins/local/hiring-signals` and
reload the window. Connect the `hiring-signals` MCP server when Cursor asks; the browser
opens the Apify sign-in.

### Claude Code

```bash
claude plugin marketplace add keyvwin/hiring-signals
claude plugin install hiring-signals@hiring-signals
```

Run `/mcp` to sign in to the `hiring-signals` server.

### Grok Bot

Connect the official Apify plugin (**Settings → Plugins → Apify → Add**, approve the Apify
sign-in), then ask for these Actors by id, for example "use
`b2bsearch/hiring-companies-finder` with previewOnly true". To give the bot the method,
paste [`skills/hiring-playbook/SKILL.md`](skills/hiring-playbook/SKILL.md) into its
instructions.

### Any other MCP client

The server is Apify's hosted MCP with these tools pre-selected:

```
https://mcp.apify.com/?tools=call-actor,fetch-actor-details,b2bsearch/linkedin-job-search-api,b2bsearch/hiring-companies-finder,b2bsearch/linkedin-jobs-scraper,b2bsearch/domain-to-decision-makers&client=hiring-signals
```

Streamable HTTP, OAuth 2.1 with dynamic client registration; an `Authorization: Bearer
<apify token>` header works where OAuth is not available.

## Try it

- "How many companies in Germany posted a data engineer job this month?" (free preview)
- "Which US companies are hiring SDRs this month? Top 25 with their hiring pace."
- "Find UK backend engineer postings from the last 30 days that mention Kubernetes, no
  agencies."
- "Which employers in the Netherlands ask for HubSpot in sales job postings, and who runs
  sales there?"
- "Give me the VP of Sales or CRO, with email, at the top 20 companies hiring account
  executives in Canada."
- "Product manager postings in France with a salary over 70,000 EUR and under 25
  applicants."
- "Which roles did stripe.com and shopify.com close since 1 October?"
- "Set up a weekly hiring watch: new US companies hiring RevOps roles, skip the ones we
  saw last week, two decision makers each."

## Pricing and the Free plan

Prices per row delivered; the tool description's price applies if it differs. Plans read
Free and Starter / Scale / Business and up:

| Tool | Price per 1,000 |
|---|---|
| `b2bsearch--hiring-companies-finder` | employers: $2.40 / $2.10 / $1.80, card and hiring signal included |
| `b2bsearch--linkedin-job-search-api` | jobs: $1.60 / $1.40 / $1.20 |
| `b2bsearch--linkedin-jobs-scraper` | jobs: $0.80 / $0.70 / $0.60 |
| `b2bsearch--domain-to-decision-makers` | $3.20 per person found on every plan, plus $4.80 per person delivered with an email ($4.30 on Scale, $3.80 on Business and up); `includeEmails: false` returns rows without emails and without that charge |
| Decision makers and recruiters added by the job and employer tools | $3.20 per person found, every plan |

Nothing is charged per search. Previews, searches that match nothing and refused inputs
are free rows, and the employer's hiring pace and the employer card columns on a job row
are free. Each run also carries an Apify start fee of $0.0002.

On the Free Apify plan each Actor gives an account 500 rows a month (found rows and misses
alike) and up to 100 rows per run; counts and previews stay free and outside that
allowance; any paid Apify plan lifts the limits.

Apify terms and privacy apply to the account you connect:
[General terms](https://docs.apify.com/legal/general-terms-and-conditions) ·
[Privacy policy](https://docs.apify.com/legal/privacy-policy).

## Disclosure

Maintained by the author of the b2bsearch Actors on Apify; no referral parameters.

## Data sources, legal basis and removal

**Sources.** Rows come from a licensed company and professional-profile database built from public professional profiles, public company pages, company websites, public job posts and public funding announcements. Email addresses are built from the company's own email format and our address records, and work emails can be checked against the company's mail server; phone numbers come from our address records

**Legal basis.** Business contact data is processed on the basis of legitimate interests (GDPR and UK GDPR Article 6(1)(f)) for business-to-business contact about a person's role. You need your own lawful basis for what you do with the results, and you must honour every opt-out you receive

**Removal.** To have a person's data removed, open an issue on any [b2bsearch Actor](https://apify.com/b2bsearch) with only the profile link or the work email, or write to support@sputnik.io. The record is removed from every b2bsearch listing

## More b2bsearch plugins

Same data and the same Apify account, split by job:

- [Full ICP Search](https://github.com/keyvwin/full-icp-search): size an ideal customer profile for free, then people, leads, decision makers, companies and job postings
- [Contact Finder](https://github.com/keyvwin/contact-finder): emails and phone numbers for people you already have, reverse email lookup, bulk enrichment
- [B2B Leads Finder](https://github.com/keyvwin/b2b-leads-finder): lead lists with emails and phones, saved-search import, weekly top-ups
- [Account Signals](https://github.com/keyvwin/account-signals): new hires and job changes at target accounts, champion tracking, lookalike companies

All of them install from one Claude Code marketplace: `claude plugin marketplace add keyvwin/b2bsearch-plugin`.

<!-- actor-links:start -->
## Apify Actors used here

- [Companies Hiring Now](https://apify.com/b2bsearch/hiring-companies-finder)
- [LinkedIn Jobs Database API](https://apify.com/b2bsearch/linkedin-job-search-api)
- [LinkedIn Jobs Scraper](https://apify.com/b2bsearch/linkedin-jobs-scraper)
- [LinkedIn Decision Maker Email Finder by Domain](https://apify.com/b2bsearch/domain-to-decision-makers)
<!-- actor-links:end -->

## License

MIT. Issues and requests: the GitHub issue tracker of this repository. Actors and
