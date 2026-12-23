---
name: ai-search-traffic-report
description: 'AI traffic report with Ryze AI: see visits, sales and landing pages from ChatGPT, Perplexity, Gemini, Claude and Copilot in Google Analytics 4 (GA4), with the trend per AI assistant. Shows the share of all visits, the trend per assistant and the pages that lose these visitors. Use when asked "how much traffic comes from ChatGPT", "is our AI traffic growing" or "which pages do AI assistants send people to". To see whether AI answers mention the brand, use ai-search-visibility-audit.'
---

# AI search traffic report

You get the number of visits AI assistants send, whether it is growing, what those visits are worth, and which landing pages to check first.

## Before you start

- This report counts **clicks** that Google Analytics can recognise as coming from an AI assistant. It does not show how often an assistant mentions the brand.
- Ask which result matters (a purchase, a lead) and which pages matter most, if the user has not said.
- Default dates: the last 28 complete days, leaving out the two newest days because GA4 may still be processing them. Compare with the 28 days before. State the exact dates.
- This skill only reads data.

## Get the data

**Live data (preferred).** Use the last 28 days unless a step says otherwise.

1. Call `ryze_list_connections`. If there are several workspaces, call `ryze_list_workspaces` and ask which one to use. If Google Analytics is not connected, offer a link from `ryze_create_connection_link` with provider `google_analytics`, or the files below.
2. `ga4_list_properties`. If there are several properties, ask which one.
3. `ga4_get_ai_traffic_by_engine` for the 28 days: sessions, users, engagement rate, purchases and revenue per assistant. It compares only the total with the 28 days before, not each assistant.
4. `ga4_get_ai_traffic_daily` for all 56 days. Add up the first 28 and the last 28 days per assistant. The days also show when a jump or a stop began.
5. `ga4_run_report` with metrics `sessions`, `engagementRate`, `keyEvents`, `ecommercePurchases`, `purchaseRevenue` and no dimensions, once for each 28 days. These are the site totals.
6. `ga4_get_ai_referrals`, then `ga4_run_report` with dimensions `sessionDefaultChannelGroup` and `sessionSource`, metrics `sessions`, `engagedSessions` and `keyEvents`, limit 500.
7. `ga4_get_ai_landing_pages` with limit 200: sessions per page and assistant.
8. `ga4_run_report` with dimensions `landingPagePlusQueryString` and `sessionSource`, metrics `sessions` and `engagedSessions`, limit 500. For AI sources, engaged sessions / sessions is the engagement rate per page.

If a tool says a plan is needed, say so once and offer the files. If an answer is `incomplete`, or `row_count` is higher than the rows you received, treat the missing rows as unknown, not zero.

**From files.** A GA4 exploration with date, session source, default channel group, landing page, sessions, engaged sessions, key events and revenue. Include all sources, or the AI share cannot be calculated.

## Checks

1. **Are all AI sources counted?** In step 6, look for the channel "AI Assistant" and for hosts such as chatgpt.com, openai.com, perplexity.ai, gemini.google.com, copilot.microsoft.com, claude.ai, deepseek.com, meta.ai and grok.com. If one is missing from the AI referral list, report it on a separate line. Never count a source twice.
2. **Size.** AI share = AI sessions / all sessions. Always show the count next to the percentage.
3. **Trend per assistant** (rule of thumb). Divide the last 28 days by the 28 before: 1.25 or more is growing, 0.8 or less is falling, anything between is flat. Under 30 sessions in either period is too small to judge.
4. **Value.** Compare engagement rate and revenue per session with the site totals. For leads, use key events per session. First call `ga4_list_key_events` to see what is counted, because small steps can be key events too. With fewer than 10 purchases or leads from AI (rule of thumb), show the number and do not compare.
5. **Landing pages to check** (rule of thumb). Flag a page with 20 or more AI sessions and an engagement rate at or below 0.6 times the site rate. Then look at the same page for all traffic with `ga4_get_top_landing_pages`. If everyone leaves, the page may be broken, redirected or slow. If only AI visitors leave, it may not answer what they were told to expect. Both are possible causes until someone opens the page.
6. **Missing pages.** Name the important pages that got no AI sessions.

## Output

Start with two or three sentences: AI sessions and share, the direction, and the biggest page problem.

| Assistant | Sessions before | Sessions now | Change | Engagement rate | Purchases | Revenue | Verdict |
|---|---|---|---|---|---|---|---|

| Landing page | AI sessions | Share of AI sessions | AI engagement rate | Site rate | What to check |
|---|---|---|---|---|---|

Finish with up to three next steps, each with the number of sessions it touches. For a page that needs new text, suggest `ai-search-content-optimizer`.

## Limits

- Visits that arrive without an AI source are not recognised. "No ChatGPT rows" means unknown, not zero.
- Clicks from Google AI Overviews and AI Mode are part of Organic Search and cannot be separated here.
- More AI clicks do not prove that the brand is mentioned more often.
- With fewer than 56 days of data, show the counts and skip the trend.
