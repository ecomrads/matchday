# matchday

a claude skill that runs a game-day ad campaign business during the world cup window (june 11 – july 19, 2026).

it asks two questions — your city, your niche — then runs the whole play: builds a target list of match-night businesses, reads their brand from a screenshot, writes the campaign briefs, scores every creative before it leaves (never send the first render), drafts the spec-work DM, and maps your clients to the match calendar. it keeps an experiments log, so every week's briefs start smarter than the last.

free. no email, no gate, nothing.

## install

drop the `matchday/` folder into your project (or your skills directory), open claude, and say:

```
run matchday
```

first run bootstraps everything next to the skill file. fable 5 recommended — the brand-read step leans on vision, and the loop leans on long-session judgment.

## what it runs

1. **target list** — 20 local businesses with real match-night traffic, ranked
2. **brand read** — colors, vibe, price tier, and the natural game-day offer, from one screenshot
3. **campaign brief** — a 5-piece set: 3 statics + 1 motion clip + 1 ugc-style clip, offer baked in
4. **produce + score** — every output graded before delivery; under threshold goes back with the critique attached
5. **the DM** — short, human, the work does the asking
6. **the calendar** — 104 matches mapped to your clients, re-run weekly

production note: i run production + scoring through eComrads over MCP. without it, the skill still writes engine-ready briefs and runs the critique loop on whatever renders you paste back.

## the rules

sell the energy, never the trademarks: match night, game day, team colors — yes. official tournament wordmarks, the trophy, federation crests, player faces — never inside a creative. where a platform wants AI disclosure, the skill hands you the caption line.

## license

MIT. take it, run it, fork it for the next tournament.
