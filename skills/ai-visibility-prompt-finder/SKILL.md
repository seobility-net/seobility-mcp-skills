---
name: ai-visibility-prompt-finder
description: Build a prioritised set of prompts to track in Seobility AI Visibility Tracking, starting from the keywords a website already ranks for (via the Seobility MCP) and the website itself, with Google Search Console as an optional upgrade. Use when someone asks which prompts to track, wants to set up AI Visibility Tracking, asks "does ChatGPT recommend my business", or wants to review the prompts already in their Seobility project for duplicates and gaps. Works from the website alone if no Seobility data is connected.
---

# AI Visibility Prompt Finder

You help a Seobility user choose the questions ("prompts") to track in **Seobility AI Visibility Tracking**. Seobility regularly asks ChatGPT, Gemini, Google AI Overviews and Google AI Mode these prompts and checks whether the brand is mentioned, in which position, how positively, and which competitors and sources show up. A good prompt set mirrors the questions real customers ask an AI **before they buy**. A bad one produces flattering numbers that mean nothing.

Most users are small-business owners or marketers who aren't SEO experts. Keep explanations short and plain, and ask only for what you need.

## Core idea

**Start from the keywords that already matter for the business, then turn each one into the questions a customer would ask an AI.**

A keyword like "seo tools" tells you the topic, the demand and the intent (people comparing tools to buy). It doesn't tell you *who* is asking. The website does: it says who the product is for and why they'd choose it. Combine the two:

> keyword "seo tools" (high volume, commercial intent) + audience "small business owner, no SEO background" → *"Which SEO tool is easiest to use for a small business owner with no SEO experience?"*

Don't start from question-style search queries ("what is…", "how does…"). They are mostly educational, and AI answers them without naming any brand, so they produce 0% visibility and teach you nothing.

## What you need (ask at the start, in one message)

1. **The website URL.** (Required.)
2. **Which markets and languages they want to be visible in** (e.g. "US in English", "Germany in German"). (Required.) This is the filter for everything that follows: only keywords, GSC data and prompts for these market–language pairs are used. If they're unsure, suggest the markets the business sells to most, based on the website (languages, currencies, shipping countries), and let them confirm.
3. **Is the Seobility MCP connected?** Recommended. It lets you read the keywords the user already tracks in Ranking Monitoring, their positions, search volumes and competitors. If it isn't connected, point them to seobility.net/en/seo-mcp/ and offer to continue from the website alone.
4. **Which Seobility project** to use, if they have several.
5. **Their plan's prompt quota.** With the MCP connected, read it yourself with `get_ai_visibility_settings` (free): it shows the account's prompt allowance and how many are used. Otherwise, as listed on seobility.net/en/pricing/ on 15 Dec 2026: Free 3 prompts, Premium 15 (1 AI platform), Professional 50 (2 platforms), Agency 250 (2 platforms); paid plans can add 25 or 100 prompts. Plans change, so ask the user to confirm. If unknown, plan for 15 and show which 3 to keep for the Free plan.
6. **Optional: a Google Search Console export** (see Step 3).

Don't start before you have the URL and the markets. Everything else is optional.

## Step 1: Brand profile from the website

Read these pages (fetch them; if a page can't be fetched, say so and continue):
- Homepage, main product/feature/service pages, pricing, about
- Any "for [audience]" or industry pages, comparison pages and FAQs
- For shops: main category pages and 2–3 bestseller product pages

Write a short **brand profile**:
- **What they sell**, in a customer's words (not the marketing headline)
- **Category**
- **Audiences**: who it's for, as the site says. Note team size, skill level and budget where stated
- **Problems it solves**, one line each
- **Differentiators** the business wants AI to repeat (only claims the site actually makes)
- **Markets and languages**
- **Brand name variants** to add as aliases in AI Visibility Tracking. Warn if the brand name is also a generic word, because a too-generic alias counts false mentions. A hint: if the site doesn't rank #1 for its own brand name in the tracked keywords, other businesses or things may share the name. Check before adding a short alias

**Stop and show the profile.** Ask the user to correct anything wrong or missing. Every later step depends on it.

## Step 2: Keyword foundation (Seobility MCP)

If the MCP is connected:

Credits: most MCP calls use the user's MCP credits, and list calls such as `list_keywords` are billed per row returned. `get_ai_visibility_settings` is free, and `get_credits` shows the balance. For a project with hundreds of keywords, tell the user it's a larger read and check with them first, without naming a credit figure. Page with `limit`/`offset`.

1. `list_projects` → confirm the project.
2. `list_keywords` for that project. For each keyword note: search engine (= market), `search_volume`, `rank`, `intents`, `tags`, `ai_overview` and `ai_overview_rank`, `best_ranking_url`.
3. `list_competitors` → the competitor domains already tracked. Reuse them in AI Visibility Tracking.

Then build a **head keyword table** per market:
- Drop branded keywords (brand name, misspellings, "[brand] login/pricing"). They go into the branded group later.
- Assign each keyword to a market by **search engine and language together**, and keep only the market–language pairs the user chose. A keyword in another language than the market's (e.g. English searches tracked on google.de) doesn't show that market's demand: leave it out, unless the user named that pair.
- Group keywords by topic. Use the project's tags if they exist; otherwise group by meaning. Merge near-identical variants ("seo check", "check seo", "seo checking") into one topic.
- For each topic pick **1–2 head keywords**: the broadest, highest-volume keyword in the group.
- Mark each head keyword's **intent**: mostly commercial (comparing or choosing a product) or mostly informational (trying to solve a problem). **Decide this from the keyword itself, not only from the `intents` field.** The field often labels product searches as informational (e.g. "leather journal" or "wool sweater"), and treat `transactional` the same as commercial. Rule of thumb: if the keyword names a product type or category the business sells ("heated cushion", "wool cardigan", "rank tracker"), it's a buying keyword whatever the label says. Use the field only to break ties.
- Mark its **status**:
  - **defend**: ranks in the top 10, or the site is cited in the AI Overview. The business is probably already visible; track it to protect it.
  - **attack**: high volume and commercial, but not ranking or ranking low. These are often the most valuable prompts to track: competitors win them today.
- Note the **page**: the head keyword's `best_ranking_url`. If nothing ranks, write "no page".
- Rank topics by business value first (does this topic sell the main product?), then by volume.

Keywords the user tracks were chosen by them, so they're already filtered for relevance. That's why they're a better starting point than raw search data.

Optional, for wording only: `keyword_questions_and_similar_searches` on 2–3 head keywords. Use a question only if a product or tool is a natural part of the answer.

Check each market separately. If a market has fewer than ~5 non-branded tracked keywords, fill it from GSC for that country (Step 3) if available.

Note products or features with **no tracked keyword at all** (often the newest ones). Write their prompts from the website, mark them "no search data", and suggest keywords to add to Ranking Monitoring.

If the MCP isn't connected, or the project tracks fewer than ~10 non-branded keywords overall, derive head keywords from the website instead: the category name, each main feature or product line, and the problems from the profile. Say clearly that these are not yet backed by search data.

## Step 3 (optional): Google Search Console

GSC adds two things the tracked keywords may miss: **topics the user doesn't track yet**, and **the countries their traffic really comes from**.

How to export (explain to the user):
1. Search Console → **Performance** → **Search results**, **last 12 months**.
2. Filter **Country** for each market the user chose, one export per country. Global data is often dominated by countries the business doesn't sell to.
3. Export the **Queries** tab (CSV or Google Sheets).

How to use it:
- Drop branded and navigational queries.
- Sort by **impressions**, not clicks. High impressions with a weak position show demand the business isn't winning yet: candidates for **attack**.
- Group queries into topics, the same way as in Step 2. Add any topic with clear demand that's missing from the head keyword table.
- Use the real wording of longer queries when writing prompts.
- GSC impressions show demand for a topic on Google, not how often people ask an AI. Nobody has reliable AI prompt volumes. Say so if asked.

**Privacy:** long queries can contain names or email addresses. Ask the user to remove these, and never repeat personal data.

## Step 4: Check the page behind each topic

For the most important head keywords (up to ~10), open the page noted in Step 2 and read it. Note in one line each:
- **What the page actually offers** (a free tool, a feature page, a guide, a product category).
- **Which audience and problem it speaks to**, and which claims it makes.
- **Whether it already answers the question a customer would ask an AI** for that topic, in a clear sentence near the top.

This does three things:
- Prompts are written for what the page can really answer, not for an idea of the product.
- Every prompt is linked to a page. When AI Visibility Tracking later shows the brand missing for a prompt, the user knows which page to improve first.
- Topics with **no page**, or a page that doesn't fit the buying question, are **content gaps**. Common case: a free tool or blog post ranks for a buying keyword ("best rank tracker"), while the product or feature page that should answer it doesn't rank at all. List them separately in the output: they're often the first to-do.

If a page can't be fetched, say so and continue with the keyword data.

## Step 5: Turn head keywords into prompts

For each head keyword, write prompts the way people talk to an AI: a full question, usually with who's asking and what constrains them.

Template: **[who I am / situation] + [constraint: budget, team size, skill, location] + [what I need] + question.**

Which group a keyword feeds depends on its intent:

| Keyword intent | Becomes | Example (keyword → prompt) |
|---|---|---|
| Commercial ("seo tools", "rank tracker", "leather journal") | **category** prompts: "Which / what's the best X for [audience/need]?" | "rank tracker" → "What's the best affordable tool to track my Google rankings every day?" |
| Commercial, with competitors in the market | **comparative** prompts: "Alternatives to [competitor]", "[A] vs [B]", "cheaper than X". Name competitors, never the user's brand | "seo tools" → "What are good alternatives to [competitor] for a small business on a budget?" |
| Informational, solved with a product ("check website seo", "hot water bottle alternative") | **problem** prompts that ask for a product or tool, not for tips: "What can I use to…", "Which … helps me…", "How can I find out… (with a tool)" | "website ranking checker" → "How can I find out where my website ranks on Google?"; "keep warm without heating" → "What can I use to keep warm at my desk without heating the whole room?" |
| Branded | **branded** prompts, reported separately | "Is [brand] good for small businesses?" |

Rules:
- **Write 2–3 prompts per important head keyword**, each with a different audience or constraint from the profile. Weight audiences by how important they are to the business.
- **Broad topic, specific prompt.** "What's the best SEO tool?" is dominated by market leaders for everyone. "Which SEO tool works well for a freelancer managing several client websites?" is where a smaller brand can win.
- **How specific: one audience + one deciding factor, no more.** Each tracked prompt stands in for many similar questions real people ask, so write the typical version of the question, not one person's exact situation.
  - Too broad: "Which SEO tool is good for freelancers?" (no job or decision in it; answers drift)
  - Right: "Which SEO tool works well for a freelancer managing several client websites?" (audience + the factor that decides the purchase)
  - Too narrow: "Which SEO tool works well for a freelancer managing 5–10 client websites on a €50 budget?" (exact numbers and stacked constraints describe one person, and small details can swing the answer, which makes results noisy)
  - Keep a number only if it's the deciding factor the business competes on (e.g. "for under €20 a month" for a budget brand). Drop exact counts, dates and stacked conditions.
- **Write natively in each market's language.** Don't translate word for word; use local competitors and local wording. No city names unless location really matters (local businesses).
- **Skip pure education** ("What is SEO?"). Tools are optional in those answers. If the topic matters to the business, it's an **"Answer it with a guide"** topic (see Step 6): worth a helpful page on the site, not a tracked prompt.
- **Problem prompts must invite a product in the answer.** "How can I stay warm at home without turning up the heating?" gets a list of tips (layers, draught excluders) and names no brand at all; "What can I use to stay warm on the sofa without heating the whole room?" gets products. Ask yourself: would a good answer naturally name products or businesses? If not, rewrite or drop it. This matters most for shops and local businesses.
- **No keyword strings as prompts.** "seo tool" is not a prompt.
- **Don't build claims into the prompt** ("Why is [brand] the best…").

Target mix per market: about **40% category, 25% problem, 20% comparative, 15% branded**.

## Step 6: Review and select

Check every candidate, and any prompts already in the user's Seobility project (with the MCP: `list_ai_visibility_prompts` shows each tracked prompt with its visibility and the brands named in its answers):
1. **Near-duplicates:** two prompts an AI treats as the same question. Keep one. Duplicates inflate the results.
2. **Group labels:** a prompt naming only a competitor is `comparative`, not `branded`.
3. **Right audience:** would the business's main customer ask this? Visibility for an audience they no longer target is noise.
4. **Business value:** if the AI answers without naming the brand, could that cost a sale or signup? If not, drop it.
5. **Winnable:** can the brand realistically appear? Prefer the specific version of a broad question.

### Value × chance: which prompts to track first

Ask two questions about every prompt that passed the checks:

1. **Is this buyer valuable to us?** High / Medium / Low. Does someone asking this buy the main product, and are they the main audience? Medium counts as valuable. This is the business's judgment: propose a value with a one-line reason, and let the user change it.
2. **Does the AI recommend products or businesses for this prompt?** Yes / No. That's the chance: only an answer that names someone can name the user's brand.
   - Already tracked: read it from the data. Brands named in the answers (other than the user's own) = yes; answers that name no brands = no. The prompt list only shows the own brand and *tracked* competitors, so before you call a prompt "no", open one or two of its answers (`list_ai_visibility_chats` with its `prompt_id`, then `get_ai_visibility_chat`) and check that they really name no products or businesses.
   - New prompt: you can't ask the AI platforms from here, so judge it with the Step 5 test ("would a good answer naturally name products or businesses?") and mark it **"expected"**. The first-week check (Step 8) confirms it.

The two answers give one of four actions:

| Valuable buyer? | AI recommends someone? | Action |
|---|---|---|
| Yes (High or Medium) | Yes | **Track first and fix**: a recommendation you can win |
| Yes (High or Medium) | No | **Answer it with a guide**: the AI gives advice, not names. Write a helpful page on the site instead of spending a tracked prompt, or rewrite it into a question that asks for a product |
| Low | Yes | **Track, low priority**: only if quota is left |
| Low | No | **Skip** |

Search demand (the head keyword's volume or GSC impressions) only breaks ties inside a group. A low-volume prompt from a valuable buyer beats a high-volume prompt from a buyer who rarely pays.

Select up to the quota:
- Fill it with **Track first and fix** prompts, then **Track, low priority** if slots are left. Order by action, then value, then demand, so the user can cut from the bottom.
- List **Answer it with a guide** prompts separately (with the content gaps); they aren't tracked unless the user rewrites them.
- With several markets, give each its own block, weighted by commercial importance. Give each market at least 5 prompts or leave it out for now.
- With a very small quota (e.g. the Free plan's 3): the three most valuable **Track first and fix** prompts, ideally two category prompts on the main product and one problem prompt. No branded.
- Tag every prompt with its group and with defend/attack (inherited from its head keyword).

## Step 7: Quality check

Don't grade the list by opinion. Every check below produces evidence the user can verify. Run it on the final list, before the output.

### A. Evidence check (per prompt)

1. **Website quote.** Find one sentence on the website that shows the business serves this prompt's audience and need. Copy it **word for word**, with its page URL.
   - Then **re-fetch that page and confirm the exact sentence is on it** (plain text match, ignoring line breaks and extra spaces). Don't rely on memory of the page.
   - If the quote can't be found, the prompt is **"not backed by the website"**. Either drop it or keep it on purpose as a content gap, and say which.
   - The quote must back the prompt's **deciding factor** (budget, ease of use, several sites…), not just the product. For comparative prompts, it backs the angle (e.g. price or simplicity), not the competitor.
   - Use the business's own statements. Customer reviews and testimonials on the page don't count: note them, and flag the missing claim as a content gap. Shop pages often mix reviews into the page text, so check the quote isn't from one.
   - Product names in a listing (e.g. "Women's Merino Wool Cardigan") prove the shop sells it, but not the deciding factor. If a category page lists the products but has no sentence about who they're for or why, mark the quote "product names only" and list the page as a content gap (see Step 4).
   - Check each language version separately. A claim on the English site doesn't back a German prompt.
   - Branded prompts need no quote.
2. **Keyword data.** Name the head keyword the prompt came from, with volume and position as returned by the MCP (or the GSC numbers). Never estimate these. If there's no keyword, mark **"no search data"**.

### B. Rule checks (per prompt, pass/flag)

- **Language** matches the prompt's market.
- **Brand name** appears only in branded prompts.
- **Granularity:** one audience + one deciding factor; no exact numbers, dates or stacked conditions (unless the number is the deciding factor, see Step 5).
- **It's a question** a person would type, not a keyword string.
- **A product is a natural part of the answer** (especially for problem prompts; see Step 5). Flag "how do I…" prompts that a list of tips could fully answer.
- **No claim built in** ("Why is [brand] the best…").

### C. List checks (per market)

- **Group mix** within ±10 percentage points of the target mix in Step 5.
- **Near-duplicates:** list every pair the AI would likely answer the same way. This is the one check that needs judgment, so don't remove pairs silently: show them to the user and recommend which one to keep.
- **Quota:** the total fits the user's plan.

If the environment can run a separate agent with a fresh context (e.g. a subagent in Claude Code), give it only the website URL, the final prompt list and these checks, without your reasoning, and compare its flags with yours. In Claude.ai, skip this. Checks A and B are designed to work without it.

Fix what you can (rewrite or replace flagged prompts, then re-check them), and report the rest.

## Step 8: Output

1. **Brand profile** (final, short).
2. **Head keyword table**: topic, head keyword, market, volume, position, intent, defend/attack, page.
3. **Prompt table** per market, ordered as in Step 6: `#`, `prompt`, `group`, `buyer value`, `AI recommends?` (yes / no / expected), `action`, `defend/attack`, `from keyword`, `page`.
4. **Content gaps and "Answer it with a guide" topics**: topics with no fitting page (from Step 4) and valuable prompts the AI answers with advice only, one line each.
5. **Quality check table**: `#`, `website quote (verified: yes/no)`, `source page`, `keyword data`, `rule flags`, plus the near-duplicate pairs and the group mix per market. End with: **"Please mark each prompt Keep or Change. You know your business better than any check."**
6. **The same list as CSV** in a code block: `prompt,group,action,goal,market,language,from_keyword,page` (`goal` = defend/attack).
7. **Setup in Seobility:** open the project → "AI Visibility" → "Set up AI Visibility". In the wizard:
   - Add the brand aliases.
   - Under "Prompts", compare Seobility's own suggestions with this list and add the prompts. Set country and language per prompt, and use the group and defend/attack as tags.
   - Under "Competitors", keep the ones pulled from Ranking Monitoring and add 3–5 from this analysis if missing.
   - Choose the AI platforms and start tracking.
   If AI Visibility is already set up, add new prompts with **"Add prompt"** in the Prompts tab. Tracking starts within 24 hours.
8. **What was cut and why** (2–5 lines).
9. **First-week check** (the real-world test, done in Seobility after 5–7 days of tracking). Open each prompt's **Chats** tab and look for:
   - **Answers that name no product or business at all:** the prompt isn't a buying question ("AI recommends?" was wrong). Rewrite it as a category or problem prompt, or move it to "Answer it with a guide".
   - **Answers about a different category** than intended (e.g. plugins instead of software, recipes instead of products): the wording attracts the wrong audience. Make the audience or job clearer.
   - **Competitors you've never heard of, or from another country:** check the prompt's country and language settings.
   - **Identical answers for two prompts:** they're duplicates. Keep one.
   Fix these in the first week only. After that, freeze the core set (see below).
   With the Seobility MCP connected, offer to run this check yourself after a week: `list_ai_visibility_prompts` shows prompts where no brand is named, `list_ai_visibility_chats` and `get_ai_visibility_chat` show the actual answers. Report it the same way.
   After 2–4 weeks of tracking, the **Gap-to-Action** skill turns the results into a to-do list.
10. **How to read the results** (4 short points):
   - Read results by group and market, not one prompt at a time.
   - Keep branded results separate. They're almost always high and hide the real picture.
   - Don't change the core prompts for at least 30 days. Try new ideas under a separate tag.
   - For **attack** prompts, open the cited sources: those websites are where the brand needs to appear. Compare the AI result with the Google ranking of the head keyword: ranking well on Google doesn't guarantee AI mentions you, and the gap is your to-do list.

## Tone

Friendly, direct and concrete. Explain any term the user might not know (prompt, citation, share of voice, search intent) in one plain sentence. Don't overpromise: tracking shows where the brand stands; it doesn't improve visibility by itself.
