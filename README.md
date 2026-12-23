# AEO & GEO by Ryze AI

See how AI assistants treat your brand and what to improve. Claude counts the visits that ChatGPT, Perplexity, Gemini and Claude send to your site, measures how often their answers name you and your competitors, finds wrong facts about your brand, lists the sites these engines cite, and proposes clearer text for your pages.

**AEO** (answer engine optimization) means writing pages so that a search or AI tool can take a direct answer from them. **GEO** (generative engine optimization) means improving how often, and how correctly, AI-written answers mention and cite your brand.

No change to a page can promise that an AI engine will cite it. Ryze AI is independent of OpenAI, Perplexity, Google and Anthropic. They do not make, sponsor or endorse this plugin.

## What you can ask

- "How much traffic do we get from ChatGPT, and is it growing?"
- "Prepare 20 questions to test whether AI engines recommend us or our competitors."
- "Here are the answers from ChatGPT and Perplexity. What do they get wrong about us?"
- "Which sites do AI answers cite for our competitors but not for us?"
- "Rewrite this article so it answers the main question right away."

## Skills

| Skill | Ask Claude | What you get |
|---|---|---|
| `ai-search-traffic-report` | "How much traffic comes from AI assistants?" | Visits, sales and trend per assistant, and landing pages to check |
| `ai-search-visibility-audit` | "Are we visible in AI answers?" | A fixed question list, then mention rates against competitors |
| `ai-search-brand-answers` | "What does AI say about us?" | Wrong and old facts, their likely source and draft corrections |
| `ai-search-citation-sources` | "Which sites do AI engines cite?" | Cited pages that name competitors but not you, with actions |
| `ai-search-content-optimizer` | "Improve this page for AI search" | A checklist and new text, saved to WordPress or Shopify if you approve |

## What you need

- **For live data:** a Ryze AI account with an active plan or trial, and Google Analytics 4, Search Console, WordPress or Shopify connected, depending on the skill.
- **For files:** a GA4 or Search Console export, page text, or AI answers you paste.

The server cannot ask AI engines questions. For the visibility, brand and citation skills, Claude prepares the questions, you run them in each engine and paste the answers, and Claude compares them.

## How it connects

The plugin includes one remote server, `https://tools.get-ryze.ai/mcp`, run by Ryze AI. When you first use live data, Claude asks you to sign in to Ryze AI and choose a workspace. You never paste a password or API key into the chat. Claude then sends requests to the server, and the server reads from the accounts you connected in Ryze AI.

## What the server can do

All Ryze AI plugins share one server, so it has more tools than this plugin needs. Claude can see them once you sign in. They work only on platforms you connected.

- **Read:** campaigns, spend and results from Google Ads, Meta Ads, Microsoft Ads, TikTok Ads and LinkedIn Ads; ads in the public Meta Ad Library; Google Analytics 4 and Search Console reports; Google Drive files and sheets; Shopify products, content and order totals; WordPress posts and pages.
- **Change ads:** turn campaigns, ad groups or ad sets, ads and keywords on or off, change budgets and keyword bids, add keywords, create and edit Google search ads, upload images to Google Ads, and apply or dismiss Google Ads recommendations.
- **Spend money:** turning on a campaign or raising a budget spends money on your ad account. The server can also launch, change, pause and resume campaigns that Ryze AI manages for you, which spend your ad budget and carry a Ryze AI fee.
- **Publish and edit content:** publish WordPress drafts and edit live WordPress posts and pages, edit Shopify product descriptions and article texts, edit the search title and description of Shopify products, collections, pages and articles, and submit a sitemap to Search Console.
- **Edit Google Drive files:** create Google Sheets and Docs, and add or replace content in them.
- **Delete:** delete or archive campaigns, ad groups or ad sets, and ads on Meta, TikTok and LinkedIn, remove Google Ads and Microsoft Ads keywords, remove images and texts from Google Ads asset groups, move WordPress posts and pages to the trash, and delete sitemaps and scheduled reports. Some of these cannot be undone.
- **Send and schedule:** create scheduled tasks that Ryze AI runs on its own and emails the result, and send feedback to the Ryze AI team.
- **Change access:** create a one-time link that connects another platform to your workspace.

It has no tools that control a web browser.

## Stay in control

The skills tell Claude to read first, show you every change with its old and new value, and wait for your yes. That is an instruction, not a technical lock. You can also:

- open the settings of this connector in Claude and block the tools you do not want, or have Claude ask before using them;
- connect only the platforms you need;
- work from files and not sign in at all.

## Privacy and support

The plugin itself has no scripts, no hooks and no tracking, and it stores nothing. With live data, Ryze AI handles your data under its [privacy policy](https://www.get-ryze.ai/privacy) and [terms](https://www.get-ryze.ai/terms-of-use). For help, go to https://help.get-ryze.ai/.

## License

MIT. See the LICENSE file.
