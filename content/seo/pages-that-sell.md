---
title: Build the pages buyers check before paying
order: 3
description: Pick buyer keywords and build the pricing, comparison and switching pages that convert.
---

> [!TLDR] Every search has an intent, and the page that meets the buyer's intent is the one that ranks and sells.
> - Pick keywords from the words buyers use, ranked by intent to buy, not by search volume.
> - Your most valuable pages answer purchase questions: price, comparisons, alternatives, switching, trial terms.
> - Build each topic outward from a product page, with guides and detail pages linked both ways.
> - Programmatic pages work only when every page carries its own real facts.

## Pick keywords from buyers' words

**Choose keywords by how close they are to a purchase, not by volume.** A thousand searches from people who will never pay are worth less than fifty from people comparing plans.

Google judges results by intent. Its [Search Quality Rater Guidelines](https://static.googleusercontent.com/media/guidelines.raterhub.com/en//searchqualityevaluatorguidelines.pdf) sort searches into four types: Know (learn something), Do (buy, download, sign up), Website (reach one site) and Visit-in-person. Raters score each result on how well it meets the likely intent. A buyer search is a Do search, and a blog post rarely satisfies it.

Find those words in three places:

- Sales calls and support questions: how people describe the problem in their own words.
- Search Console, filtered to buying queries ("pricing", "vs", "alternative", "for [role]").
- Google autocomplete for specific problems.

Search each phrase and look at what ranks. Live results show Google's current reading of intent and the page format buyers expect: a list, comparison, tool or guide. Group searches needing the same answer onto one page. In a crowded space, narrow to one buyer and one use case ("crm for dentists", not "crm").

> [!TRICK] Find keywords you can actually rank for
> - LowFruits and KWFinder find long-tail keywords with low competition, which are easier to rank for.
> - AnswerThePublic lists the questions people search.
> - Keywords Everywhere and Keyword Surfer show search volume beside Google's results while you search.
>
> This list comes from an SEO consultant who sells a strategy database and names tools without results. Run what they find through the buyer-intent filter above.

> [!TRICK] Three filters before you write a page
> From Nicholas Dulait, who co-founded ChatSEO, an SEO agent he sells.
> 1. **Intent**: search the keyword. If blog posts and a definition box rank, skip it for now. If product and category pages with prices rank, it's a target.
> 2. **Your size**: if the top 10 are all big brands, mark it "later".
> 3. **Already yours**: Search Console → Performance → filter on the exact search → Pages tab. If one of your pages already shows up, improve that page instead of writing a second one for the same search.
>
> If an AI model helps you sort keywords, give it volumes from a real tool and tell it never to estimate them. Any volume without a tool behind it is a guess.

## Build the pages buyers check before paying

Start with the question holding up a sale. These five kinds of pages can answer it.

- **Pricing.** "What will our whole team pay?" [Figma](https://www.figma.com/pricing/) prices each kind of seat separately. Show plan limits, discount terms and trial terms beside signup.
- **Comparisons.** "Which of these two fits?" [Asana](https://asana.com/compare/asana-vs-trello) puts both products in the same table, including features Trello has too.
- **Alternatives.** "What could we switch to?" [Zapier](https://zapier.com/blog/slack-alternatives/) groups Slack replacements by the reason to switch, from voice chat to self-hosting.
- **Migration guides.** "Can we shut down Jira after the move?" [Linear](https://linear.app/docs/jira-to-linear) explains when a CSV import leaves attachments as links back to Jira. Show what transfers and how to check it before cancelling.
- **Feature and integration demos.** "Will clients get a Zoom link?" [Calendly](https://calendly.com/integration/zoom) tells you where the link appears when someone books and which plans support it.

Put a trial or demo button on every one.

> [!TRICK] Match the page to the question
> Look at your last few support emails. Which question could you answer once for everyone? Try one of these six ideas from Qais's list of pages for software companies.
>
> | Buyer question | Page to borrow from |
> | --- | --- |
> | Can we charge by usage? | **Use case.** [Stripe](https://stripe.com/use-cases/saas) shows how a software company can bill by seat or by usage and handle upgrades. |
> | What would I earn on each sale? | **Free tool.** [Shopify](https://www.shopify.com/tools/profit-margin-calculator) lets you factor shipping and the cost of winning a customer into the calculation. |
> | What should I write down? | **Template.** [Atlassian](https://www.atlassian.com/software/confluence/templates/meeting-notes) gives you meeting minutes to reuse, with a place for who does what by when. |
> | Can I use it yet? | **Changelog.** [Linear](https://linear.app/changelog/2026-12-17-orbit-launches) links to a beta signup and marks another feature as coming soon. |
> | Is an orphan page a problem? | **Glossary.** [Ahrefs](https://ahrefs.com/seo/glossary/orphan-page) defines the term, shows a page it deliberately left unlinked and explains how to fix accidental ones. |
> | Can I do this myself? | **Documentation.** [GitHub](https://docs.github.com/en/get-started/using-github/hello-world) walks you through an edit and shows where to check that it reached the main branch. |
>
> If a sentence on your pricing page settles the question, put it there. Save a separate page for a job that needs one.

TheoAGI, who read 66 SEO articles for a playbook, says AI answers cite these decision pages ("X vs Y", "X alternatives", "best X for one kind of person", "X pricing") too, because people read them right before choosing. That's TheoAGI's reading, not a measured result.

> [!TRICK] Rules for a decision page
> These numbers come from the SEO skills TheoAGI reviewed. Treat them as rules of thumb, not tested thresholds.
> - Google the query first. If 6 or more of the top 10 are the same type of page, build that type. If they're all blog posts and you sell a product, skip it.
> - Two keywords share one page when 4 or more of their top 10 results match.
> - Answer in the first 40 to 80 words, and name your product. AI engines lift passages, not whole pages, and Google's [passage ranking](https://developers.google.com/search/docs/appearance/ranking-systems-guide) judges sections of a page too.
> - A "best of" list has 5 to 8 options. 3 reads as an advert, 25 as a directory.
> - Take every price from the vendor's own page and mark it "checked on" with the date.
> - Give every option one real drawback, yours included. Don't rank yourself first in your own list.
> - Add one thing the top 10 lack (your own number, test or screenshot) and show how you got it.

## Grow topics from a product page

**Start from the product page, not from a blog idea.** Practitioners call this topical authority: covering a subject well enough that Google treats you as a source on it. That's a practitioner idea: Google's only published [topic authority](https://developers.google.com/search/blog/2023/05/understanding-news-topic-authority) system covers news. What Google does document is that links between your pages [help it find and understand them](https://developers.google.com/search/docs/crawling-indexing/links-crawlable).

1. Choose the product page the topic should lead to.
2. List the buyer questions around it.
3. Write one broad guide that covers them.
4. Give the detailed questions their own pages.
5. Reuse existing answers instead of writing duplicates.
6. Link the guide and the detail pages to each other, both ways.
7. Expand into the same buyer's next problem.

> [!TRICK] Decide when two questions need two pages
> Qais suggests a page for a profession (`/for/[profession]`) and one for a feature (`/features/[feature]`). Draft the first sentence of each. Here are two ways to introduce Calendly's reminders.
>
> - **[For recruiters](https://calendly.com/solutions/recruiting).** Remind candidates about their interview, then follow up with next steps.
> - **[Automated messages](https://calendly.com/scheduling/automated-communication).** Choose who gets an email or text before or after a meeting.
>
> Cross out the job title. If the two answers now say the same thing, keep one page. Here one explains what to tell candidates and the other explains which messages you can automate.

## Programmatic pages need real data

**Programmatic pages work only when each page answers a distinct buyer need with specific facts**, not when you swap a keyword into the same text. Programmatic SEO generates many pages from one template and a data source. Dmitry Korzhov describes turning a 500-row spreadsheet (cities, products, comparisons) into one page per row in an afternoon; Borja Fat adds that distinct-facts rule.

> [!TRICK] Build pages from one spreadsheet
> - Tools: Claude Code, GitHub, Vercel, a spreadsheet, Google Search Console.
> - Combine categories with real buyer needs. Examples: "crm for dentists", "hubspot vs salesforce".
> - Merge combinations that would need the same answer.
> - Store verified facts in the spreadsheet; the template pulls them in.
> - Review a small draft batch and check the copy before generating the rest.
> - Link each page to the matching offer.
> - Publish, watch Search Console for 60 days, and fix the pages Google drops. Korzhov notes Google indexes thin pages slowly and removes them later.

> [!RISK] Scaled content abuse
> Google's [spam policies](https://developers.google.com/search/docs/essentials/spam-policies) name two traps here:
> - **Scaled content abuse:** many pages made mainly to rank, "no matter how it's created", AI or not.
> - **Doorway abuse:** many similar pages for cities or regions that all funnel to one destination.
>
> Hundreds of near-identical pages can get dropped or penalised. If a row has no facts of its own, don't make it a page.
>
> Pace matters on a new site too. Dulait's earlier business plan generator had real demand and low competition, yet never ranked: a brand-new domain with no brand searches or backlinks, publishing fast enough to look like generated content. Start slower than you can produce. The authors TheoAGI read suggest 1 to 4 new pages a week; they disagree on the number, not the direction.

> [!FORM] Your purchase pages
> 1. Which of the five purchase pages do you already have: pricing, comparisons, "alternative to X", migration guides, feature and integration demos?
> 2. Which one is the first missing?
> 3. A headline for that page.
> 4. Three bullet points for that page.

> [!DO] List your purchase pages
> Fill in your purchase pages above, then download them.

> [!CHECK] Which pages do buyers look for before they pay?
> Pricing, comparisons against each rival, "alternative to X" pages, migration guides, and feature or integration demos. Put a trial or demo button on every one.

> [!CHECK] One keyword gets 1,000 searches from casual readers, another gets 50 from people comparing plans. Which do you target?
> The 50. Choose SEO keywords by how close they are to a purchase, not by search volume.

> [!CHECK] Why does every programmatic SEO page need its own real facts?
> Pages that only swap a keyword into the same text count as scaled content abuse and can get dropped or penalised. If a row has no facts of its own, don't make it a page.

## Sources

- [Google: Search Quality Rater Guidelines (2025)](https://static.googleusercontent.com/media/guidelines.raterhub.com/en//searchqualityevaluatorguidelines.pdf)
- [Google Search Central: A guide to Google Search ranking systems](https://developers.google.com/search/docs/appearance/ranking-systems-guide)
- [Google Search Central: Understanding news topic authority (2023)](https://developers.google.com/search/blog/2023/05/understanding-news-topic-authority)
- [Google Search Central: SEO link best practices](https://developers.google.com/search/docs/crawling-indexing/links-crawlable)
- [Google Search Central: Spam policies for Google web search](https://developers.google.com/search/docs/essentials/spam-policies)
- [@Ahmadullah_Faiz on ten kinds of pages for software companies](https://x.com/Ahmadullah_Faiz/status/2136469261443027094)
- [@Ahmadullah_Faiz on pages for professions, features and switching products](https://x.com/Ahmadullah_Faiz/status/2137555555610976441)
- [@borjafat: buyer keywords, purchase pages, topical authority, programmatic pages](https://x.com/borjafat/status/2116164330014007296)
- [@korzhov_dm: programmatic SEO from one spreadsheet](https://x.com/korzhov_dm/status/2118984106335756532)
- [@hridoyreh: keyword research tools](https://x.com/hridoyreh/status/2118957811581526027)
- [@NicholasDulait: keyword filters, duplicate pages and a new domain that never ranked](https://x.com/NicholasDulait/status/2120063043614716174)
- [@TheoAGI: the one SEO/GEO playbook distilled from 66 articles](https://x.com/TheoAGI/status/2120163220312699025)
