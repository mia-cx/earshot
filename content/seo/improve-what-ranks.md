---
title: Improve the pages that already rank
order: 4
description: Use Search Console data to add missing answers to pages Google already trusts.
---

> [!TLDR] A page Google already shows has data on what searchers wanted from it, so improving it beats starting from nothing.
> - Your fastest SEO gains come from improving top pages, not writing new ones.
> - Search Console shows which queries a page gets seen for but doesn't answer. Add those answers.
> - Answer the main question in the first two paragraphs, and link pages where a reader wants to go next.
> - Give Claude your data and a playbook so it can run these checks every week.

## Start with pages Google already trusts

**A page that already ranks is closer to a win than a page that doesn't exist.** Google already shows it for real searches. If it sits on page 2 or 3 (positions 10 to 30), @asaio87 reads that as relevant but incomplete. Add what's missing and it can climb.

Search Console shows what's missing. Each page's Queries tab lists searches it appeared for, including ones the article never mentions. Add those answers. The tab [hides anonymised queries and stops at 1,000 rows](https://support.google.com/webmasters/answer/17010575), so a query missing from it doesn't mean the page never showed for it.

Give changes time to show up. Google's [SEO Starter Guide](https://developers.google.com/search/docs/fundamentals/seo-starter-guide) says updates take anywhere from a few hours to several months, and advises waiting a few weeks before judging. @asaio87 gives it one to three months.

> [!TRICK] Refresh a top page from its own query data
> From @asaio87, who runs an SEO agency.
>
> 1. Search Console → Performance → Pages. Sort by clicks, then impressions. Take the top 10.
> 2. Get the data into Claude: connect Search Console through an MCP connector, or click a page → Queries tab → Export, and upload the zip. Use the last 3 months, not 7 days.
> 3. Run this prompt:
>
> ```
> My site is [URL]. Here's my GSC data for the last 3 months: [pull via connector or attached export]
> Find my top 10 pages by clicks and impressions
>
> For page #1, list queries with impressions that the article doesn't directly answer or mention
> List queries ranking in positions 10–30
>
> For each one, tell me exactly where it belongs: new H2, new paragraph, FAQ entry, or a tweak to an existing sentence
> Rewrite only the sections that need to change, don't rewrite the whole article
>
> Current article: [paste or URL]
>
> Stop after page #1 and wait for me before moving to the next.
> ```
>
> 4. Search Console → URL Inspection → Request indexing for each updated page. Once is enough: Google says [asking again won't speed it up](https://developers.google.com/search/docs/crawling-indexing/ask-google-to-recrawl).
> 5. Wait until URL Inspection shows Google has recrawled the page. That's a checkpoint, not the result: a crawl doesn't guarantee the change reaches search results. Judge the edit on queries from after the crawl, over a window as long as the one you compare it with, leaving out the last 3 days, because [Search Console data usually takes 2 to 3 days to appear](https://support.google.com/webmasters/answer/17010575). Then repeat.

> [!TRICK] The Monday version
> Nicholas Dulait (who sells an SEO agent, ChatSEO) runs a lighter loop for one hour every Monday:
> 1. Search Console, last 28 days: list searches where your average position is 5 to 15, with clicks, impressions and the ranking page.
> 2. Group them by page.
> 3. For the 3 pages with the most impressions, decide what to add or change so the page answers those searches better.
> 4. Skip any page you edited recently that Google hasn't crawled since. Dulait waits 60 days. URL Inspection [shows the last crawl date](https://support.google.com/webmasters/answer/9012289), which is a better test: Google says crawling takes a few days to a few weeks.

## Other refreshes worth doing

- Find pages losing clicks. Compare against the same season last year so a recurring dip doesn't look like a new problem.
- Update old prices and screenshots.
- Merge pages that cover the same thing, and redirect the old URLs to the merged one.
- Rewrite weak titles (see *Test titles for quick wins*).

**Pages can overlap in meaning without sharing words.** Google's [neural matching](https://developers.google.com/search/docs/appearance/ranking-systems-guide) matches the concepts in a search to the concepts in a page, not just its words. An embedding model turns each page into a list of numbers that captures its meaning, so you can measure how close any two pages are.

> [!TRICK] Map your pages by meaning
> From @SearchForRyan, a former SEO consultant, who had an AI model build this audit as two Python scripts:
>
> 1. Embed every page with two free models, [all-MiniLM-L6-v2](https://huggingface.co/sentence-transformers/all-MiniLM-L6-v2) and [BGE](https://huggingface.co/BAAI/bge-small-en-v1.5), and score how close each pair of pages is.
> 2. Score each page against your main keyword and the related searches around it, to see which ones your content doesn't answer yet.
> 3. Label each page by topic and plot them, so overlapping pages and loose clusters show at a glance.
> 4. Map the internal links within each cluster, so you notice when a cluster stops linking together.
> 5. Turn the scores into a brief: which pages to rewrite, which to merge.
>
> Their own plot shows 783 of 881 pages packed into one tight cluster of local directory pages. A cluster that tight is the first place to look for near-duplicates.
>
> Close in meaning doesn't prove two pages compete. Before you merge a pair, open each page's Queries tab in Search Console. Merge only if both show for the same searches.
>
> They report 45% more traffic within 7 days. That's one person's claim, and faster than the few weeks Google says changes take to show.

## Answer the question up front

**Put the answer in the first two paragraphs.** Journalists call this the inverted pyramid. Amy Schade at the [Nielsen Norman Group](https://www.nngroup.com/articles/inverted-pyramid/) explains why it fits the web: people skim, and can stop at any point and still get the main idea. Skip the 300-word warm-up story.

Check that the main keyword appears in three places: the title, the meta description and the first paragraph. Keep the title matching the H1, and give the page a useful share image.

Treat the meta description as click copy, not a ranking lever: Google [builds most snippets from the page itself](https://developers.google.com/search/docs/appearance/snippet) and uses your description only when it fits the search better.

> [!TRICK] Check the intro and get title options
> From @asaio87:
>
> ```
> Here's my article: [paste]
> Main keyword: [keyword]
>
> Check if the main query is answered within the first 2 paragraphs. If not, rewrite the intro so it is
>
> Check that the main keyword appears in the title, meta description and first paragraph
> Give me 3 title options under 60 chars and 3 meta descriptions under 155 chars
>
> Keep my tone of voice, no fluff, no filler words
> ```
>
> Google sets no length limit. It cuts titles and descriptions to fit the screen, so these numbers are rough targets.

## Link where a reader wants to go next

**Link every page you care about from at least one other page, with anchor text that makes sense out of context.** That's the floor in Google's [link guidance](https://developers.google.com/search/docs/crawling-indexing/links-crawlable): internal links show Google which pages matter and help readers keep going. As a rule of thumb, @asaio87 adds 3 to 5 per article, only where a reader would actually click.

- Link articles to the product pages they relate to.
- Link to orphan pages (pages nothing else links to).
- Link from established pages to pages close to page one.
- Put the link next to the question it answers, and describe the destination in the anchor text. Vary the wording.
- Put key guides and product pages in the footer.
- Measure clicks on internal links to see which ones work.

> [!TRICK] Get internal link suggestions
> From @asaio87:
>
> ```
> Here are my pages with their URLs and main keywords: [paste list]
>
> Suggest internal links between them. For each one give me the source page, target page, the exact sentence where it fits, and the anchor text. Only suggest links a reader would actually click. Max 3–5 per article.
> ```

## Make it a weekly job for Claude

These checks repeat, so hand them to an agent with a written playbook. Borja Fat describes this setup; he sells a Claude SEO connector (Distribb).

- Give Claude your website, product facts and Search Console data. Pick one tactic list and have it work through it.
- Connect Search Console (MCP connector) and your CMS so Claude can prepare page edits.
- Keep a playbook file: product facts, writing examples, instructions, finished examples. Add every correction you make.
- Schedule page and citation checks, and have Claude open each published URL to confirm changes went live. Log finished jobs and failures so nothing runs twice.
- Track starting metrics and edits, sales by landing page, UTM-tagged links, and profile calls and bookings.

*Give the bot your context, not clever prompts* goes deeper on playbooks.

## Save this for month three on a new domain

**A new domain doesn't have Search Console data yet.** Striking-distance fixes, title tests and pruning all need months of queries and positions. Start them in month three, and wait 2 to 3 months before judging any change.

> [!TRICK] The order for a new domain
> From TheoAGI's playbook, distilled from the articles they read:
> - **Week 0:** the checks in *Get your site found at all*, Bing Webmaster Tools, and a first run of your buyer questions (see *Track the questions buyers ask AI*).
> - **Launch:** Search Console, sitemap, directories.
> - **Month 1 on:** one decision page a week, with a video for each.
> - **Month 3:** open Search Console and start the refreshes in this lesson.

> [!DO] Refresh your top page
> Export the last 3 months of queries for your top page from Search Console, run the refresh prompt above, and add the first suggested section to the page.

> [!CHECK] In Search Console, where do you find what a ranking page is missing?
> The page's Queries tab. Searches the page appears for but never mentions are what to add.

> [!CHECK] Your article opens with a 300-word story before it gets to the point. What do you change?
> Answer the main question in the first two paragraphs. Then check the main keyword appears in the title, the meta description and the first paragraph.

> [!CHECK] Why improve a page ranking at positions 10 to 30 before writing a new one?
> Google already shows that page for real searches, so adding the answers it's missing can move it up. A brand-new page starts from nothing.

## Sources

- [Google Search Central: SEO Starter Guide](https://developers.google.com/search/docs/fundamentals/seo-starter-guide)
- [Google Search Central: Ask Google to recrawl your URLs](https://developers.google.com/search/docs/crawling-indexing/ask-google-to-recrawl)
- [Search Console Help: Performance report data discrepancies](https://support.google.com/webmasters/answer/17010575)
- [Search Console Help: URL Inspection tool](https://support.google.com/webmasters/answer/9012289)
- [Amy Schade, Nielsen Norman Group, *Inverted Pyramid: Writing for Comprehension* (2018)](https://www.nngroup.com/articles/inverted-pyramid/)
- [Google Search Central: Control your snippets in search results](https://developers.google.com/search/docs/appearance/snippet)
- [Google Search Central: SEO link best practices](https://developers.google.com/search/docs/crawling-indexing/links-crawlable)
- [Google Search Central: A guide to Google Search ranking systems](https://developers.google.com/search/docs/appearance/ranking-systems-guide)
- [Sentence Transformers: all-MiniLM-L6-v2 model card](https://huggingface.co/sentence-transformers/all-MiniLM-L6-v2)
- [BAAI: bge-small-en-v1.5 model card](https://huggingface.co/BAAI/bge-small-en-v1.5)
- [@asaio87: query-gap refresh, intro check and internal link prompts](https://x.com/asaio87/status/2119171723849245031)
- [@borjafat: refresh moves, internal links and the Claude SEO playbook](https://x.com/borjafat/status/2116164330014007296)
- [@borjafat: running SEO with Claude and Search Console](https://x.com/borjafat/status/2119227612258054502)
- [@NicholasDulait: the weekly positions 5 to 15 loop](https://x.com/NicholasDulait/status/2120063043614716174)
- [@TheoAGI: the one SEO/GEO playbook distilled from 66 articles](https://x.com/TheoAGI/status/2120163220312699025)
- [@SearchForRyan: a content audit that maps pages by meaning](https://x.com/SearchForRyan/status/2133849732757836172)
