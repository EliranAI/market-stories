# How to write the daily update (data.json)

Reader: Eliran, a long-term passive investor who buys an S&P 500 tracker every month and does not know market jargon. He wants to understand "what happened today" as someone with no market background.

## Language (Hebrew)
- Very simple, warm Hebrew. Short sentences. One idea per slide.
- Every term gets explained the first time it appears: use the slide's `term` field ({w, d}) or explain it in the sentence. Analogies from daily life are good (grades average, price of bread).
- Translate percentages into something tangible when it helps ("on every 1,000 ILS, about 60 agorot").
- Always connect back to him: "the index you invest in", "you own a small piece of this company".
- No buy/sell advice, no price predictions. Informational only.
- No jargon left unexplained: תשואת אג"ח, מכפיל, JOLTS, ISM, basis points etc. If a number is not needed to understand the day, leave it out.

## Structure
- `slides`: 5 to 7 slides. Order: (1) what the S&P 500 did, in plain terms; (2) the other indices, briefly; (3) the standout company or sector and why; (4-5) the big picture (jobs, prices, interest) explained simply; (6) what's coming this week, with Israel times; (7) "what this means for you" for a monthly long-term buyer.
- `report`: overview, movers, macro, ahead, longterm, terms (a small glossary of the words used today), sources (https only).
- `indices`: S&P 500 first, labelled "(המדד שלך)".
- Dates and times in Israel time. Market data = the most recent US close.
- Check numbers against at least one closing report and list it in sources.

## When to update
Mornings after a US trading day: Tuesday to Saturday mornings Israel time, each covering the previous US session (Saturday covers Friday). Sunday and Monday mornings have no new close; skip them, and skip mornings after US market holidays.
