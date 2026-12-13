# DataForSEO Pricing: How Much Is a SERP Page, Which Queue Do You Need, and What Doubles the Bill? (Full API Rate Table)

DataForSEO has no monthly plan and no pricing tiers. You put money into a prepaid balance, at least $50 to start, and every API call draws down that endpoint's rate: $0.0006 for a page of Google results in the Standard queue, $0.0012 in Priority, $0.002 in Live mode. The balance never expires. A new account gets $1 of trial credit plus a free Sandbox, and there is no recurring free allowance after that.

That paragraph is the whole pricing model. The rest of this article is about the gap between that rate card and what your card actually gets charged, because the base price only buys one page of ten results and a handful of ordinary-looking parameters multiply it.

One thing to settle first: DataForSEO is an API. It returns structured JSON for search results, keyword volumes, Labs data, backlinks and on-page crawls. There is no dashboard, no project list, no charts. If you want a tool you log into on Monday morning, this isn't it. If you're feeding data into your own app, a spreadsheet, an n8n workflow or an AI assistant, the per-unit numbers below are hard to beat.

> **Quick pick:** Most readers should use the Standard queue, top up the $50 minimum, and spend a week in the free Sandbox before paying for anything. Tracking 500 keywords a day at top-10 depth costs roughly $9 a month that way. 👉 [See DataForSEO's current pay-as-you-go rates](https://try.dataforseo.com/cash20)

## There are no plans, so here is the entire rate card

DataForSEO doesn't sell packages, seats or tiers, so a "which plan" table would be fiction. Each API has its own billing unit, and a request can be billed per page, per task, per item, per row or per page crawled. Below is the full product line with the unit each one charges.

| API | Billing unit | Price | Modes | Start here |
| --- | --- | --- | --- | --- |
| SERP API (Google organic) | Per page of up to 10 results | $0.0006–$0.002 | Standard, Priority, Live | [Check SERP rates](https://try.dataforseo.com/cash20) |
| Keywords Data (Google Ads) | Per task of up to 1,000 keywords | $0.06 Standard / $0.09 Live | Standard, Live | [Check keyword data rates](https://try.dataforseo.com/cash20) |
| DataForSEO Labs | Per task + per item returned | $0.012 + $0.00012 | Live only | [Check Labs rates](https://try.dataforseo.com/cash20) |
| Backlinks | Per task + per row returned | $0.024 + $0.000036 | Live only, up to 1,000 rows | [Check Backlinks rates](https://try.dataforseo.com/cash20) |
| On-Page (instant pages) | Per page | from $0.00015 | Live | [Check On-Page rates](https://try.dataforseo.com/cash20) |
| On-Page (screenshot) | Per task | $0.0048 | Live | [Check screenshot rates](https://try.dataforseo.com/cash20) |
| Domain Analytics | Per task | from $0.012 | Live | [Check Domain Analytics rates](https://try.dataforseo.com/cash20) |

A few readings of that table matter more than the rest.

Keywords Data is billed per task, and one task holds up to 1,000 keywords. Getting search volume for 100,000 keywords means 100 tasks, which is $6 in Standard mode or $9 in Live. The number of keywords that come back doesn't change the bill. Google Ads Live requests are capped at 12 per minute per account, and Standard tasks take one to three hours.

Labs and Backlinks are the opposite: the task fee is small and the per-item charge is what adds up. One Labs task plus 1,000 returned items costs $0.132. One Backlinks task plus 1,000 rows costs $0.06, which is the figure DataForSEO puts in its own page title.

## Three queues, identical data, 3.3x price spread

The Google SERP API sells the same organic results at three speeds.

| Queue | Price per page (10 results) | Per 1,000 pages | Typical turnaround |
| --- | --- | --- | --- |
| Standard | $0.0006 | $0.60 | ~5 minutes average, 45-minute target |
| Priority | $0.0012 | $1.20 | ~1 minute |
| Live | $0.002 | $2.00 | ~6 seconds |

Standard posts a task and you collect the result later; collecting it is free, and you're billed when you set the task, not when you read it. Priority moves you to the front of the queue for double the Standard price. Live answers in a single request at a bit over three times Standard.

The only thing you're buying with the extra money is latency. Location, language and device settings don't change the price, so ranking a site in Germany costs the same per page as ranking it in the US. If Google returns fewer results than you requested, DataForSEO refunds the difference.

For nightly rank tracking, paying 3.3x for six-second answers makes no sense. For a chatbot that has to answer a user in the next ten seconds, Standard's five-minute average is useless and Live is the only option that works.

## What rank tracking actually costs per month

The formula is short: **keywords × pages × checks per month × $0.0006**. "Pages" means blocks of ten results, so top 20 is two pages and top 100 is ten.

| Keywords | Top 10 | Top 20 | Top 50 | Top 100 |
| --- | --- | --- | --- | --- |
| 100 | $1.80 | $3.60 | $9 | $18 |
| 500 | $9 | $18 | $45 | $90 |
| 1,000 | $18 | $36 | $90 | $180 |
| 2,000 | $36 | $72 | $180 | $360 |

Daily checks, Standard queue, 30 days a month. Checking only on weekdays (about 22 runs) cuts roughly a quarter off those numbers; checking weekly cuts about 85%.

Two multipliers sit outside the table. Every additional market is a separate results page, so tracking the same 500 keywords in the US and the UK doubles the bill. Mobile and desktop count as two separate pages as well. The same 500 keywords at top-10 depth in the Live queue cost $30 a month instead of $9.

Scale doesn't change the unit economics. 100,000 SERPs cost $60 in Standard or $200 in Live. Crawling a 10,000-page site once with the basic On-Page crawl costs about $1.50. Pulling 1,000 ranked keywords for each of 20 competitors, which is 20 Labs tasks and 20,000 items, comes to $2.64.

## Five settings that quietly multiply a request

This is where a $0.002 call turns into a $0.01 call, and where most of the "DataForSEO is cheap" and "DataForSEO burned my balance" stories both come from. Examples use the Live base price.

| Setting | Effect on price | Live example |
| --- | --- | --- |
| Search operator in the keyword (`site:`, `intitle:`, `inurl:`) | 5x the base price, per operator | $0.01 with one operator |
| `depth` above 10 | One more base price per extra 10 results, rounded up | depth 15 bills as 20 results: $0.004 |
| `calculate_rectangles` | One more base price | $0.004 |
| `load_async_ai_overview` | One more base price | $0.004 |
| `people_also_ask_click_depth` | $0.00015 per click | 4 clicks add $0.0006 |

The depth rounding is the one people get wrong most often. Asking for 11 results costs the same as asking for 20, because billing works in blocks of ten. If you only need to know whether a page ranks in the first ten, don't request 20 "just in case."

The AI Overview flag is a newer trap. Google often loads the AI Overview after the main results, so waiting for it means an extra billing unit on every check. If you're tracking 1,000 keywords daily, that flag alone takes you from $18 to $36 a month in Standard.

For Labs and Backlinks, the risk isn't a multiplier, it's volume. Both bill per item or row returned, and a broad query can return 1,000 rows in one call. Always set an explicit limit on each request. 100,000 backlink rows cost $6, which is fine when you meant it and annoying when you didn't.

The last control isn't a parameter. The dashboard lets you set daily spending caps per account or per individual endpoint, and you should turn them on before anything runs unattended. An agent stuck in a retry loop can fire thousands of requests before you look at your phone. The MCP server itself is free; you only pay for the API calls behind it, which is exactly why the cap matters.

## The $50 minimum is the real decision point

You cannot spend $2 to test a live idea. The trial credit is $1, and everything past it requires the $50 top-up. There's no postpaid option and no per-month billing, so the smallest real commitment is fifty dollars.

The $1 goes further than it sounds. At Standard SERP rates it covers roughly 1,600 result pages, which is enough to run a realistic sample of your actual workload and see the invoice math. The free Sandbox goes further still: it returns sample responses for every endpoint without touching your balance, so you can finish the integration before spending a cent.

Whether the $50 is a problem depends entirely on whether you'll keep using the API.

- **Building something that runs continuously.** $50 is roughly five months of a 500-keyword daily rank tracker. Not an issue.
- **Doing one batch of keyword research for a single project.** You may spend $3 and leave $47 sitting there. It never expires, so the money isn't lost, but it's parked in an account you may not reopen.
- **Wanting a dashboard and a login for your team.** The $50 isn't the obstacle; the missing interface is.

If you're in the second or third group, this is the wrong purchase, and no amount of per-unit savings fixes it.

👉 [Open a DataForSEO account with the $50 minimum top-up](https://try.dataforseo.com/cash20)

## How it compares to the tools you're probably also considering

The comparison is lopsided, because these products solve different problems. Semrush and Ahrefs sell a finished application; DataForSEO sells the data layer underneath applications like them. SerpApi is the closest thing to a direct competitor.

|  | DataForSEO | SerpApi | Semrush | Ahrefs |
| --- | --- | --- | --- | --- |
| Entry cost | $50 top-up, never expires | 250 searches/month free, then $25 for 1,000 | $139.95/month (Pro) | $129/month |
| API access | The product itself | Included in plans | From the $549/month Advanced plan | From Lite, 200,000 units/month |
| 15,000 searches | $9 Standard / $30 Live | $150 (Production) | n/a | n/a |
| Month with no work | $0 | Plan still billed | Plan still billed | Plan still billed |
| Interface | None | Minimal | Full dashboard | Full dashboard |

SerpApi has two things DataForSEO doesn't: a recurring free allowance of 250 searches a month, and a legal indemnity included in every plan. If you need fewer than 250 searches a month, SerpApi's free tier covers you and there is no reason to fund a DataForSEO balance at all. If your volume is steady and large, the price gap is dramatic: 15,000 searches run $150 on SerpApi's Production plan against $9 in DataForSEO's Standard queue.

Semrush and Ahrefs win on a different axis. They give you projects, reports, historical charts, team seats and someone to call. A month where nobody logs in still costs $139.95 or $129. That's a fair trade for an agency that lives in the dashboard, and a bad one for a developer who needs a JSON array.

## What people who've paid for it say

On G2, DataForSEO holds **4.4 out of 5 across five reviews**, posted between October 2025 and October 2026. The sample is too small to call a consensus, but the themes are consistent with how the product is built.

Reviewers praise the pay-as-you-go model for exactly the reason you'd expect: work that comes in bursts doesn't justify a subscription. Setup took one reviewer under two minutes. Another highlighted how much structured data comes back from a single SERP request, including organic results, AI Overviews, citations, People Also Ask, related searches and forum results. Support responses, several reviewers note, arrive within a minute or two on live chat.

The complaints are equally specific. The web interface looks dated. The API surface is large enough that new users don't know which endpoint fits their case. One reviewer from October 2025 argued that search volume figures don't line up with Keyword Planner and read higher than Semrush or Ahrefs, which is worth knowing if search volume accuracy is the whole reason you're buying. None of the reviewers described the pricing itself as unfair.

## Which setup fits your workload

The rate card rewards a specific kind of usage, so here are the rules I'd apply.

- **Fewer than 250 searches a month.** Don't open an account. SerpApi's free tier covers it.
- **Daily rank tracking of 500 keywords or fewer, top 10.** Standard queue, roughly $9 a month. The $50 top-up lasts over five months.
- **Rank tracking with a client-facing dashboard.** Buy a tool that has one. DataForSEO gives you the data and nothing to show a client.
- **Live answers inside an AI assistant or chatbot.** Live mode, from $0.002 a page. Accept that depth and flags will push it higher.
- **Bulk Labs or backlink pulls.** Set a per-request row limit and a daily endpoint cap before the first call, not after.
- **Site audits at scale.** On-Page at $0.00015 a page makes a 10,000-page crawl cost about $1.50, which is the cheapest item on this list.

Two things to confirm before you pay. First, run your real query shape through the Sandbox so you see which fields come back and whether you need depth beyond 10. Second, set the daily spending limit in the dashboard before you point any script or agent at a live endpoint; that single setting is the difference between a $9 month and a surprise.

👉 [Start with the Standard queue and a $50 balance](https://try.dataforseo.com/cash20)
