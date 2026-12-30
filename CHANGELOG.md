# earshot

## 0.4.0

### Minor Changes

- f3356d9: See how ten software sites answer buyer questions and test whether a buyer's constraint changes which products ChatGPT recommends.
- 53adca2: Build a statistics page even without your own data. A real citation shows how to spot a number that changes meaning when you turn it into a percentage.
- 7ebb162: Learn how to turn your first B2B sales calls into paid deals. The first 100 users lesson also covers warm intros and when to start using outreach tools.
- 0106fcd: Search engines and AI crawlers read Earshot as a course: every page describes it as a free online course in schema.org structured data. The home page and the map add every module and lesson, each module page its lessons, and lessons and worksheets say which course they belong to.
- fc0df87: Improve the pages that already rank now shows how to map your pages by meaning with free embedding models, to find pages to rewrite or merge, and how to confirm two pages compete in Search Console before merging them.
- 031e58f: Test a change to your agent's instructions on two past jobs. The Search Console example shows how to catch a bot that avoids mistakes by skipping useful work.
- 26bb401: Use Calendly's interview reminders to decide when a profession and a feature need separate pages. See how Linear helps buyers check what survives a switch from Jira.
- eeae3c0: Let an agent run your SEO now shows how to connect your agent to Google's own Search Console server, read-only, including AI Overviews and AI Mode traffic, with a prompt that finds pages competing for the same searches.
- 8516037: Give your agent a search report from Google, Bing or Yandex. The new prompt checks your top pages and calculates what share of Google Web clicks came from AI answers.

### Patch Changes

- ea0209b: The home page's search description fits in 160 characters, so search results show it whole.

## 0.3.1

### Patch Changes

- 1a1af52: llms.txt, the Markdown copy of each page and the agent skill files stay out of search results, so a search lands on the page itself.

## 0.3.0

### Minor Changes

- 6eb9f51: Nine worksheets for one goal each, from your positioning and your audience to where to find them, your go-to-market plan and your first marketing agent. Each gathers the questions the lessons ask, shares your answers with them, and copies a ready prompt that hands your answers to the matching agent skill. The landing page lists them under Start lesson 1, after the command that installs the skills.
- 700189b: Add a Resources page listing 73 tools the lessons use, each with what it's for, its lesson, and a note when the person recommending it sells it.

### Patch Changes

- 8deb937: Search engines can index every page: your map, Review and the diagram lab join the sitemap. Only error pages stay out of search.
- e82f872: Your map, Review and the diagram lab have a meta description, which Bing Webmaster Tools flagged as missing.

## 0.2.0

### Minor Changes

- 683081f: Lessons can be read aloud in Mia's voice, section by section. Each section with narration has a play button beside its heading, in the left gutter, that reads the section through to the next box, diagram or topic, highlighting each word as it's spoken. Click a word to jump there; select text to pause. On phones, a Listen button reads from where you are.

### Patch Changes

- 91d37ae: Ten lessons now match their sources more closely: UK email consent rules, the GEO study's 30 to 40%, when Google shows a new title, launch rules on Hacker News, retention benchmarks, and how far agents and their tools should reach.
- 03dc74a: New lesson, *Make your landing page look designed on purpose*: pick the style before any code, sketch five hero layouts side by side, add one signature touch that fits the product, and keep motion to the hero.
- 03dc74a: *Give strangers a reason to care* adds three first lines that stop strangers, a comparison people can check, and launching something small every week. *Show the product at its extreme* cuts the demo to a 45-second clock.

## 0.1.5

### Patch Changes

- a329bb2: The AI search lessons add Ramp's test of which pages AI passes an offer on from: start with pages AI already cites, count the AI bots in your logs, and track each AI separately. Showing bots content people don't see is flagged as cloaking.
- e400dff: The "What marketing is" and "Writing that gets read" lessons now match their sources: practitioners' opinions are labelled as theirs, study numbers are exact, and the X feed facts follow X's 2026 code.
- b1daaab: The Launching, Outreach and Keep and convert lessons now say only what their sources say: claims that went further are narrowed, practitioners' claims are credited to them, and two dead or moved links are fixed.
- aca2c16: The backlinks, AI search and agents lessons now match their sources more closely: DeepSeek's agent timings, X's reply rule and the CAN-SPAM opt-in exception are corrected, a few claims are narrowed to what the research says, and moved source links point to their current pages.
- 23b9603: The "Search engines" and "Content that builds a brand" lessons now match their sources: Google's title and spam examples are quoted as Google wrote them, practitioners' claims are labelled as theirs, and the Buffer and Wiebe numbers are exact.
- f91ae38: The X, video and "Stay sharp" lessons now match their sources: X facts follow X's code and its history, dated model notes say when they're from, and every study finding links the paper that states it.
- c9dd936: When the browser blocks the clipboard, Copy lesson link shows the link in a box to copy by hand. "Copied" no longer carries over to the next lesson, and lessons without their own share image describe the course image correctly.
- 4e1efb0: Finishing the last lesson now opens the course map, where your progress and review cards wait, instead of the home page.
- 8a97e86: Each lesson has its own link preview, with the lesson title in its module's colour, and a Copy lesson link button at the end that copies the live address.
- a329bb2: New lesson, *Scale outbound without burning your market*: warm intros, one scored market table, signal-ranked accounts, who presses send, and a 30 to 60 day contact cap. *Fix cold email by its symptoms* adds an offer test.
- a329bb2: *Find your first 100 users* adds an hourly Reddit lead watch: an agent finds posts from people asking for what you make, and you write each reply yourself.
- 2cfb09c: Returning readers see Continue with lesson N as the main button on the home page, or Review on your map once they have finished, with Start lesson 1 as a small link beside it. The hero also counts the sources the lessons cite.
- eeac58b: Module pages describe themselves in one line for search results, and llms.txt opens with where to start: the course home, the first lesson and the sources.
- a329bb2: *Let an agent run your SEO* adds a verdict for each of the ten most-starred AI SEO repos on GitHub, and warns that mass-producing AI articles across sites is scaled content abuse.

## 0.1.4

### Patch Changes

- 142592c: Worksheets have a Check my work button: it copies the lesson and your answers as a review prompt to paste into Claude or ChatGPT. The footer links to GitHub Discussions for questions and ideas.
- 68511d1: The AI agents lessons now start from the research behind them, from Anthropic's and OpenAI's agent guides to the BCG field study and OWASP's agent security list, and say plainly where the original posts overreach.
- 1f1317e: The landing page, footer and sources page say what the course stands on: the studies, books, guides and essays each lesson cites, and the posts that apply them.
- 582a84b: The Backlinks and AI search lessons now open with the research behind each idea, from Google's own documentation and the PageRank paper to peer-reviewed studies of what AI search cites, and they correct the claims that research disputes.
- e4a162f: The "What marketing is" lessons now open with the research behind each idea (Sharp, Binet and Field, Godin, Dunford, Christensen, Fitzpatrick, Rumelt, McClure) and correct claims the evidence doesn't support, such as spending most of your time on retention.
- cc35ddb: The Keep and convert and Stay sharp lessons now open with the research behind each trick, correct the claims the evidence disputes, and the reading list adds eight classic marketing books.
- 37504ae: The Launching and Outreach lessons now start from the research behind each tactic, from Paul Graham, *Traction*, Cialdini, Berger and Milkman, and platform rules, and correct the claims that research disputes.
- a89956a: The search engine lessons now open with what Google, Bing and the research say, and correct the tips that the sources contradict.
- be11618: The writing and content lessons now open with the research behind each tip, from Nielsen Norman Group, Caples, Fogg, Cialdini, Binet and Field, Pulizzi and others, and correct the claims that research doesn't support.
- c713bd9: The X and Video lessons now start from the research and X's own ranking code, and correct the claims that didn't hold up, like reading one mute as cancelling 89 likes.

## 0.1.3

### Patch Changes

- 55a10f8: Each release tells Bing and the other IndexNow search engines that its pages changed, so they recrawl them without waiting for their own schedule.
- 03e2dda: The first page you open paints sooner: its styles arrive inside the page instead of as separate files.

## 0.1.2

### Patch Changes

- 038e385: Earshot's address is seo.mia.cx again. earshot.mia.cx shows the same pages, and search engines are pointed to seo.mia.cx.
- fbe7487: Lessons tell search engines and AI assistants what they are: an article with its reading time and the X posts it was rewritten from. Shared links get large image previews, and phone browsers tint their toolbar to match the page.

## 0.1.1

### Patch Changes

- 9c71359: Earshot lives at earshot.mia.cx. Links to seo.mia.cx redirect to the same page there.

## 0.1.0

### Minor Changes

- 4383480: First public release on seo.mia.cx: 63 lessons across 13 modules, a landing page, the gtm, seo and marketing-agents agent skills at `/.well-known/agent-skills/`, and a Markdown copy of every lesson for agents.

### Patch Changes

- 5f525cf: Earshot has its own icon: an ear in a rounded tile, in browser tabs, bookmarks and on home screens.
- 2a0bf30: Keep the header, page content and Review footer from jumping as fonts and saved cards load.
- 086fb9b: Add a styled, noindex error page with a page title and links to lesson 1 and the map.
- 64b568c: The technical SEO checklist prompt asks before removing any noindex tag, adds structured data only for what a page shows, and no longer promises page one by Monday. The AI citation routine no longer suggests schema or `llms.txt` as a citation lever.
