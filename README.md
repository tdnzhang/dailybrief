# Morning News Digest

A scheduled task for [Claude Cowork](https://claude.ai) that generates a personalized, Economist-style morning news digest every day at 6am — pulled from Gmail newsletters, enriched with live web search, and saved as a styled HTML webpage.

This isn't a standalone script. `SKILL.md` is the actual prompt/config that Claude executes autonomously on a schedule — think of it as declarative automation written in natural language rather than code. It runs inside Claude Cowork, which has access to a Gmail connector, web search, and a file system to write the output to.

## What it does

Every morning, the task:

1. **Pulls newsletters from Gmail** — searches a fixed list of senders (Techpresso, ByteByteGo, Bloomberg, The Hustle, Not Boring, Lenny's Newsletter, The Pragmatic Engineer, NYT, WSJ, Al Jazeera) for anything received in the last 24 hours.
2. **Enriches thin/paywalled stories** — if a newsletter email is just a teaser + link, it searches the web for a free, credible source (Reuters, AP, BBC, Al Jazeera, The Verge, MIT Tech Review, etc.) to fill in the real facts, and cites it.
3. **Supplements low-volume days** — if fewer than 4 newsletters come in on a given day, it runs targeted web searches per section (Tech & AI, World, Opinion, Culture) instead of stretching thin material or padding with filler.
4. **Applies a fixed editorial taste profile** — a calibration block in the prompt encodes what "good" looks like for this particular reader: technical deep-dives over headline reporting in Tech & AI, contrarian/data-driven trend pieces in Culture, and a civil-military/institutional-integrity angle in World coverage, alongside a job-search ★ flag for companies of interest.
5. **Writes a structured 20-minute read** — The Brief (3 bullets), Tech & AI, World, Opinion Worth Reading, Culture & Curiosity, and an Editor's Note — in a consistent Economist-inflected voice with inline source attribution throughout.
6. **Saves it as a self-contained HTML file** — a single-file styled webpage (serif body text, restrained red accent, magazine-style typography), no external dependencies or JavaScript required.

## Setup

1. **Connect Gmail** in Claude Cowork (Settings → Connectors). The task needs `search_threads` / `get_thread` access to read newsletter emails.
2. **Copy `SKILL.md`** into a scheduled task in Cowork — either paste its contents in when creating a new scheduled task, or use it as a reference/template if you're recreating this from scratch.
3. **Set the schedule.** This one runs `0 6 * * *` (6am daily, local time). Cowork applies a small deterministic jitter at dispatch so it won't fire at exactly :00 every day.
4. **Update the file path.** The output path is hardcoded to `/Users/tiffanyzhang/Documents/DAILY NEWS/digest-[DATE].html` — change this to wherever you want your own digests saved.
5. **Update the sender list and taste calibration.** The sender list, the ★ flag company list, and the entire "Story Selection Calibration" section are tuned to one specific reader. Swap these out for your own newsletters, interests, and job-search targets.
6. **Run it once manually first.** The first run may pause for a permission prompt on the Gmail connector — approving it there means future scheduled runs won't stall waiting on approval.

## Notes on adapting this

- The "calibration" section is the highest-leverage part of this file to customize — it's what turns a generic news roundup into something that actually reflects one person's taste (what counts as a "gold standard" story, what's second-tier, what tone to strike). Rewrite it for whoever's reading.
- The HTML styling spec in Step 4 is deliberately prescriptive (font stack, accent color, max-width, what gets bold vs. italic) so that every day's output looks consistent even though the content is generated fresh each time. Adjust the design tokens there to taste.
- This pattern generalizes well beyond news: any Gmail-sourced, web-enriched, personally-curated summary (job listings, competitor news, industry-specific rollups) can reuse the same shape — pull → enrich/supplement → apply a taste filter → render.

## Files

- `SKILL.md` — the scheduled task prompt, as currently configured.
