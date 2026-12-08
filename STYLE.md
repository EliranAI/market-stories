# How to write the daily update (data.json)

Reader: Eliran, a long-term passive investor who buys an S&P 500 tracker every month and has no market background. He wants short, interesting stories about specific companies and their ripple effects, not index numbers. No long text.

## What to pick
- 3 to 4 stories from the most recent US session, each about a specific company or sector event (earnings, a government decision, a new technology, a CEO in trouble, a big deal).
- Prefer stories with a clear chain: event at company X -> effect on Y (competitors, suppliers, customers, a whole sector, another country) -> a general lesson.
- Index numbers appear only once, in the one-line `summary`.

## Each story = exactly 3 slides
1. `step: "מה קרה"` - the event, 1 to 2 short sentences.
2. `step: "אפקט הדומינו"` - who else was affected and why, 1 to 2 sentences, with the moves (%).
3. `step: "מה לומדים"` - the general pattern ("trouble for the leader = opportunity for rivals", "fear in one place = demand elsewhere"), and how it connects to his S&P 500 holding (is the company in the index? how big a part?).
- Max ~35 words per slide. Very simple Hebrew. Explain at most one term per slide with `term` {w, d}.
- "Opportunity" is framed as understanding how markets work, never as advice to buy or sell a specific stock. No price predictions.
- Every story has a `source` {n, u} (https) of the main article used. Cross-check numbers with a second source when possible.

## Fields
`date` (YYYY-MM-DD of the US session), `label` (Hebrew day + date), `summary` (one line), `stories[]`: `id` (unique per day), `title` (1 word, for the ring), `icon` (chip, shield, down, up, health, globe, coin), `color` (deep hex, white text must read on it), `headline`, `teaser`, `slides[3]`, `source`.

## When to update
Tuesday to Saturday mornings Israel time, each covering the previous US session. Skip Sunday and Monday mornings and mornings after US market holidays.

## Micha Stocks summary (every morning, including Sunday and Monday)
- Source: his podcast "מיכה סטוקס מגיש" on Apple Podcasts (episode title, description and chapter list): https://podcasts.apple.com/il/podcast/id1707589009?l=he&see-all=true (the plain URL can return a stale cached copy). YouTube and Telegram are blocked from the refresh environment; the summary is based on the episode page, not on listening to the audio.
- Add one story with `id` "micha-<MMDD>", `title` "מיכה", `icon` "mic", `color` "#92400e", 3 slides: (1) what he covered, (2) what he says is coming, (3) one idea/tool he explained, translated for a monthly long-term investor. Short, in our own words, no long quotes.
- `source` = the episode's own Apple Podcasts link. Replace the previous day's Micha story; keep it last among the news stories.

## Company reports (earnings) - beyond price moves
Eliran wants content based on what companies publish in their reports and what's expected as a result, not only price moves.
- After a notable company (prefer S&P 500 members) reports: one story `title` "דוח", 3 slides: (1) "מה הדוח הראה" - revenue/profit vs what analysts expected, in plain numbers; (2) "מה החברה צופה" - its new guidance vs before; (3) "מה לומדים" - why the stock reacted (beat/miss vs expectations, guidance), the general lesson.
- Sundays (or the first update of the week): one preview story `title` "השבוע" listing the week's big reports (max 4), one slide each: when (Israel time), what the company promised/what analysts expect, what to watch; plus a closing "מה לומדים" slide.
- Explain terms (רווח למניה, תחזית/גיידנס, צפי אנליסטים) with `term`. Use analysts' consensus and company guidance from reputable previews; when sources disagree on a number, use the company's own guidance or leave it out.
- Total stories per day: max 5 news stories (including Micha), so the screen stays clean. Drop the weakest market story if needed.
