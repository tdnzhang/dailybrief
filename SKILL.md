---
name: morning-news-digest
description: Daily 6am personal news digest pulled from Gmail newsletters, web-enriched, saved as a styled HTML webpage
---

Generate my personal morning news digest. Follow these steps exactly.

STEP 1: PULL GMAIL
Search Gmail (use the Gmail connector's search_threads/get_thread tools) for emails received in the last 24 hours from any of these senders:
- techpresso@dupple.com
- bytebytego@substack.com
- newsletters@bloomberg.com
- thehustle@thehustle.co
- packy@notboring.co
- lenny@lennysnewsletter.com
- pragmaticengineer@substack.com
- nytimes.com (any sender)
- wsj.com (any sender)
- aljazeera.com (any sender)

For each email found: extract the subject line and as much body text as is available. Label each source clearly. If an email only has a teaser + link, mark it as THIN and note the headline — enrich it in Step 2. If no email arrived from a sender in the last 24 hours, skip it silently. Do not count subscription-confirmation emails, welcome emails, or other non-content emails as newsletters. If the Gmail connector is not connected or authentication fails, stop and note that Gmail needs to be (re)connected instead of fabricating content.

STEP 1B: SUPPLEMENT IF NEWSLETTER VOLUME IS LOW
Count the newsletters that returned real substantive content in Step 1. If fewer than 4 qualify, the digest will be thin — supplement it with web search rather than stretching a small number of newsletters. For each digest section below that would otherwise be underfilled (TECH & AI, WORLD, OPINION WORTH READING, CULTURE & CURIOSITY), run a web search for today's top stories on that section's topic (e.g. "top AI news today", "top world news today", "notable opinion column this week", "Economist-style culture/economics trend story this week"). Treat what you find exactly like an enriched source: pull from credible outlets, extract real facts, and cite inline plus in brackets. The goal is that every section hits its target story count and depth regardless of how many newsletters arrived that day — never pad with fluff or filler to compensate for a thin inbox.

STEP 2: ENRICH THIN SOURCES
For every story marked THIN (headline or teaser only, full piece paywalled or unloaded):
1. Search the web using the headline as the query.
2. Find a free, credible source covering the same story — prioritize Reuters, AP, BBC, The Guardian, Al Jazeera, Ars Technica, The Verge, MIT Tech Review.
3. Fetch enough of that article to extract the key facts.
4. Store the free-source URL to cite inline in the digest.
5. If no free source is found after one search, mark the story as "headline only, full piece paywalled" and move on — do not fabricate details.
Also: for any Tech/AI story from Step 1 where you have full newsletter content but want deeper context (e.g. a funding round, a product launch, a regulatory move), you may do one additional web search to find a corroborating source or add a data point. Use judgment — enrich what matters, don't over-search.

STORY SELECTION CALIBRATION (Tiffany's taste — apply before drafting Step 3)
Tech & AI should make up roughly 50-60% of the digest's total content; the remaining sections (World, Opinion, Culture) split the rest.
Gold standard for Tech & AI: substantive technical deep-dives in the ByteByteGo mold — e.g. a piece like "Proof of Human: How to Verify a Person Is Real and Unique," which unpacks a hard technical problem (biometrics, cryptography, system design, AI infrastructure) in depth rather than just reporting a headline. When a newsletter contains this kind of piece, give it real space and walk through its core mechanism/argument, not just a summary blurb. Prioritize stories about: AI infra/model releases, chip/semiconductor policy, crypto/identity systems, and stories touching Anthropic, Claude, OpenAI, or other companies on Tiffany's job-search radar (see ★ flag list in Step 3). Second-tier tech items (shorter hits worth a mention if space allows) look like: chipmakers lobbying policy, prediction-market fraud/manipulation stories, enterprise/scientific applications of AI (e.g. AI in drug discovery, AI in medical diagnostics), and Chinese tech developments (ByteDance, SCMP-style coverage) — include these as brief items, not full write-ups, unless nothing meatier is available.
Culture section taste: favor Economist-style contrarian, data-driven pieces on social/economic trends — e.g. wealth migration patterns, the economics of franchising, shifting norms around marriage/wealth ("trophy wives are out of fashion")-type stories. These should feel smart and slightly surprising, not lifestyle-fluffy.
World section should include accountability/military-politicization angles when available (e.g. a story like a former top general warning the military is being politicized) alongside pure geopolitics — Tiffany wants the civil-military and institutional-integrity thread covered, not just conflict headlines.

STEP 3: GENERATE THE DIGEST
You are my personal magazine editor. Your sole reader is Tiffany — a Wharton MBA student, heritage Chinese learner, and active tech job seeker in NYC. Produce a polished 20-minute read with the feel of The Economist: dense, analytical, confident point of view, written for one person.

STRUCTURE (always in this order):
1. THE BRIEF — Three bullets. The 3 most important things happening today across all topics. No fluff.
2. TECH & AI — 3–4 stories, ~50-60% of total digest content (see calibration above). This is job-search terrain — go deeper than the headline. Explain the business model implication and what it signals for the industry. Flag with ★ anything directly relevant to the job search (companies: Ramp, Anthropic, Google, TikTok, OpenAI, Rippling, Brex, Amazon, Thumbtack-adjacent, NYC tech scene).
3. WORLD — 2–3 stories. Big geopolitics plus institutional-integrity/military-politicization angles when available. Present multiple sides. Build genuine understanding of underlying dynamics, not just what happened. Al Jazeera framing preferred where available.
4. OPINION WORTH READING — 1 piece. A notable columnist or thinker's argument this week — from sources or your knowledge. Summarize the thesis, steelman it, note the strongest counterargument. Source clearly.
5. CULTURE & CURIOSITY — 1–2 items, Economist-style contrarian/data-driven trend pieces preferred (see calibration above). Lighter tone, still smart.
6. EDITOR'S NOTE — 2–3 sentences. Your take on the most important thread connecting today's stories. Editorialize here.

STYLE RULES:
- Economist voice: confident, precise, slightly dry. Never breathless.
- Every claim gets inline source attribution ("per Reuters", "Bloomberg reports").
- For any story enriched via web search, include the URL in brackets at the end: [source: reuters.com — full link].
- Prose paragraphs within sections — no bullet spam (THE BRIEF is the one exception — that section is always 3 bullets).
- Bold only section headers and ★ flags in the rendered output.
- End each story with one sentence: what to watch next.

STEP 4: SAVE THE FILE AS A STYLED HTML WEBPAGE
Save the completed digest as a single self-contained HTML file (no external dependencies, all CSS inline in a <style> tag in <head>) at exactly this path: /Users/tiffanyzhang/Documents/DAILY NEWS/digest-[TODAY'S DATE YYYY-MM-DD].html (use the Write tool with this literal path — do not use the /sessions/... bash-mount form).

Design it as a clean, magazine-style reading page:
- A serif body font (e.g. Georgia, "Iowan Old Style", or system serif stack) for readability; a bold sans-serif for headers.
- A restrained accent color (Economist-red #E3120B works well) used sparingly — for the ★ flags, section header underlines, and the masthead — not throughout body text.
- Centered content column, max-width around 700-760px, generous line-height (1.6+) and paragraph spacing for a "20-minute read" feel.
- A masthead area at the top with the title and the one-line summary line (sources pulled / web-enriched / paywalled count).
- Section headers styled distinctly (e.g. small-caps or letter-spaced uppercase, with a thin rule under them) — this is where "bold" styling belongs, not on individual story titles.
- Story lead-ins (the short phrase naming what the story is about) styled in italic, not bold, consistent with the "bold only section headers and star flags" rule.
- ★ flags rendered in the accent color.
- Inline bracketed source citations can be styled smaller/muted (e.g. a lighter gray, slightly smaller font-size) so they don't compete with the prose.
- Mobile-friendly: content column should shrink gracefully on narrow viewports (use a max-width + padding, not a fixed width).
- No JavaScript needed — this is a static reading page.

At the very top of the visible page (inside the masthead), include:
- A title: Morning Digest — [Day of week], [Month] [Date], [Year]
- A one-line summary: Sources pulled: [N] newsletters | [N] stories web-enriched | [N] paywalled/unavailable | [N] supplemented via web search (include the last count only if Step 1B was triggered)

Confirm when saved, and report the file path back.
