# Firecrawl Free Trial: How Many Free Credits You Get, Whether You Need a Card, What Happens When They Run Out, and How Much You Pay After (Full Plan Table)

Firecrawl does not have a time-limited free trial. It has a permanent free tier: **1,000 credits every month, reset monthly, no credit card required**. When the credits run out, requests return HTTP 402 instead of turning into an automatic charge, because the Free plan has no pay-as-you-go option. For most people searching for a Firecrawl free trial, that free tier *is* the trial, and it renews every month without an expiry date.

What follows covers the parts the trial question never quite answers: how much work 1,000 credits actually buys, where the free tier stalls, how students can get 10,000 credits, what you can do with no API key at all, and what each paid tier really costs per thousand credits.

> **Quick take**
> - Try the Free plan first. 1,000 credits a month, no card, no end date.
> - Running a few thousand pages a month? Hobby billed annually is **$16/month** for 5,000 credits.
> - Running around a hundred thousand pages a month? Standard billed annually is **$83/month** for 100,000 credits.
>
> 👉 [Start with the free 1,000-credit account](https://firecrawl.link/frvps)

## All Firecrawl plans and prices at a glance

| Plan | Monthly price | Annual (billed yearly, per month) | Credits per month | Concurrent browsers · scrape rate | Purchase |
| --- | --- | --- | --- | --- | --- |
| Free | $0 | n/a | 1,000 | 2 · 10 req/min | [Open a free account](https://firecrawl.link/frvps) |
| Hobby | $19 | $16 (save 16.7%) | 5,000 | 5 · 100 req/min | [Choose Hobby](https://firecrawl.link/frvps) |
| Standard | $99 | $83 (save 16.7%) | 100,000 | 25 · 500 req/min | [Choose Standard](https://firecrawl.link/frvps) |
| Growth | $399 | $333 (save 16.7%) | 500,000 | 50 · 5,000 req/min | [Choose Growth](https://firecrawl.link/frvps) |
| Scale | $749 | $599 (save 20%) | 1,000,000 | 100 · 10,000 req/min | [Choose Scale](https://firecrawl.link/frvps) |
| Enterprise | Custom | Custom | Custom | Custom | [Talk to sales about Enterprise](https://firecrawl.link/frvps) |

Prices are in USD and take effect from September 4, 2026. The annual column shows the monthly equivalent, but you pay the full year up front. Monthly billing costs exactly the amount in the second column.

## What 1,000 credits actually buys

A plain markdown scrape costs 1 credit per page. Crawl costs 1 credit per page, and a map call costs 1 credit. Search is **2 credits per 10 results, rounded up per block of ten**, so 11 results bill as 4 credits, and any result page you then scrape adds its own per-page cost. Roughly, 1,000 credits is about 1,000 basic pages or around 500 searches with no scraping.

Format options stack on top of the base cost:

- JSON output via LLM extraction: **+4 credits per page**
- `question` or `query` format: +4 per page
- `highlights` format: +4 per page
- Audio or video transcription: +4 per page
- PII redaction: +4 per page, and each extra PDF page adds another +4 on top of its +1 parsing cost
- Zero Data Retention: +1 per page
- PDF parsing: +1 per PDF page

Firecrawl's own docs give two worked examples: a JSON scrape with ZDR bills **6 credits per page**, and a JSON scrape with PII redaction bills **9 credits per page**. So the "1,000 pages" figure only holds for straight markdown. If you are feeding an extraction pipeline, the free tier is closer to **200 pages a month**. That gap is the single most common reason people burn through the free allowance in a week and assume something is broken.

The enhanced proxy is the exception worth knowing: `proxy: "enhanced"` and automatic escalations cost the same 1 credit as a basic request, with no separate retry charge.

## Where the free tier will stall

The Free plan gives you **2 concurrent browsers** and a rate limit of **10 requests per minute** on `/scrape`, `/map` and `/search`. On `/crawl`, `/agent` and `/interact` it is **2 requests per minute**. The queue holds up to 50,000 waiting jobs, the same as Hobby and Standard, but with only two browsers a large crawl will bottleneck on throughput long before it bottlenecks on credits.

Queue time counts against the request's `timeout` parameter, so a job sitting behind other work can time out before it starts. Jobs stuck in the concurrency queue expire after a maximum of 48 hours.

There is no soft landing when credits run out. The Free plan excludes pay-as-you-go, so requests return **HTTP 402** until the next billing cycle. Unused credits do not roll over. Support is community-level, and the Free plan does not include a Data Processing Agreement, a shared Slack channel, SSO/SAML or multi-organization team management.

One billing rule catches people new to the API: a page that responds with an error status such as 403 or 404 is still returned to you and **costs 1 credit**. A scrape that returns no result at all is not charged.

👉 [Compare the free allowance against Hobby side by side](https://firecrawl.link/frvps)

### The old "500 credits" claim

Some third-party pages still describe a one-time 500-credit allowance or "first 500 pages free." That is out of date. Both the current pricing page and the billing documentation state 1,000 credits per month, resetting at the start of each monthly cycle. Size your expectations against 1,000.

## Three ways to get more credits without paying

**The student program.** Verified students get **10,000 free credits**. The requirements are a valid academic email address, enrollment at a college, university or accredited program, and use for educational or personal projects. After signing up, enter the coupon code under Settings → Billing and the credits land instantly.

**Keyless access.** The hosted MCP keyless endpoint exposes exactly Search, Scrape and Parse with no API key. Official clients, the CLI, the SDKs and the REST API also include Interact in the keyless tier, and the cloud research, developer and government search endpoints work without a key. It is free but capped per IP address per day by **two limits at once**, a daily request count and a daily credit count, with 429 returned when either is hit. Crawl, extract, map and batch scrape are not available without a key.

**Research and Government Index endpoints.** `search_papers`, `related_papers`, `inspect_paper` and `read_paper` are free on every plan, including the Free plan. The per-minute limits are 100 calls for the Research Index and 300 for the Government Index, identical across plans. Daily caps run 1,000 calls on Free, Hobby and Standard, 2,000 on Growth, and unlimited on Scale and Enterprise, resetting at 00:00 UTC.

The Agent endpoint is still in preview with **5 free runs per day**, then dynamic token-based pricing beyond that.

## What each plan really costs per thousand credits

Inside the plan allowance, Standard works out to about **$0.99 per 1,000 credits** on monthly billing and roughly **$0.83** on annual billing. Extra credits bought in $5 increments cost **$2.50 per 1,000** on Standard. Hobby is $3.80 per thousand monthly and about $3.20 annually, with top-ups at $5 per thousand. Growth lands at $0.80 per thousand with top-ups at $2. Scale is $0.75 per thousand with top-ups at $1.

Extra credits are always more expensive than the credits bundled in a plan. If you find yourself topping up regularly, moving up a tier is cheaper than buying your way through the month. The $5 top-up buys 1,000 credits on Hobby, 2,000 on Standard, 2,500 on Growth and 5,000 on Scale, which is why the effective rate improves as you move up.

Annual billing saves 16.7% on Hobby, Standard and Growth and 20% on Scale, but it requires paying the whole year at once. If your usage is still unproven, start monthly and switch once the curve flattens.

👉 [See what the Standard allowance covers](https://firecrawl.link/frvps)

## Billing mechanics that trip people up

**Crawl pre-flight checks are not what they look like.** Omit `limit` and the system defaults to a ceiling of 10,000 pages, but the initial credit check validates only **1 credit**. It does not reserve credits for the whole crawl, and pages are billed as they are processed, so a large crawl can run out of balance partway through. Pass an explicit `limit` and the pre-flight check actually tests that number; if the request is denied, Firecrawl tries lowering the limit to your remaining balance and returns 402 if no positive limit works.

**Batch scrape and crawl bill asynchronously.** Credits are deducted per page as each page finishes, so the usage panel may lag anywhere from a few minutes to a few hours after you submit. Polling the status endpoint is free.

**Subscription coupons only exist inside the Stripe checkout flow.** Use one when you first subscribe or when you change plans; once checkout completes, there is no way to apply it retroactively. Credit coupons are separate: redeem them on the Billing page, where they sit apart from your monthly plan allowance and survive plan changes.

**Marketplace billing is available.** Firecrawl is sold through AWS Marketplace and Google Cloud Marketplace, so the charge lands on your cloud bill, and a Google Cloud private offer can draw down an existing spend commitment.

## FAQ

**Does the free tier expire?** No. It refreshes every month. Unused credits do not carry over to the next cycle.

**Do I need a credit card?** No.

**Will I be charged automatically when credits run out?** No. The Free plan has no pay-as-you-go, so requests return HTTP 402 until the next cycle begins.

**Can I crawl a whole site on the free plan?** You can, but two concurrent browsers and 1,000 credits a month are hard limits. A crawl without an explicit `limit` defaults to a 10,000-page ceiling, well beyond what the free allowance can pay for.

**How do students claim the 10,000 credits?** Sign up with an academic email, then enter the coupon code under Settings → Billing. The credits appear immediately.

**What does Interact cost?** Between 2 and 7 credits per browser minute, with a one-minute minimum. Sessions that use a `prompt` bill at 7 credits per minute; Playwright `code`-only sessions bill at 2. Zero Data Retention adds 2 more, making it 9 or 4 respectively.

## How to choose

Rare, small jobs: stay on Free. A few dozen to a few hundred markdown pages a month fits inside 1,000 credits.

A few thousand pages a month, or heavy use of JSON extraction that multiplies the per-page cost: Hobby at $16/month billed annually is the first paid step, and the annual discount is the same 16.7% you get on Standard.

Around 100,000 pages a month: Standard is where the per-credit price drops by roughly a factor of four compared with Hobby, so it is the tier worth jumping to rather than stacking top-ups.

Hundreds of thousands to a million credits with high concurrency: Growth and Scale. Enterprise is the only tier with SSO/SAML, SCIM, Zero Data Retention, API key locking and static egress IPs, so regulated buyers usually end up there regardless of volume.

Two things to confirm before you pay: annual pricing is charged as one upfront payment, and credits beyond your plan allowance cost more per thousand than the ones inside it.

👉 [Claim the free 1,000 credits and check current pricing](https://firecrawl.link/frvps)
