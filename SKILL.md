---
name: matchday
description: Run a game-day ad campaign business during the world cup window (june 11 – july 19, 2026). Builds a city target list of match-night businesses, reads brands from screenshots, writes campaign briefs, produces + scores creative sets through a never-send-the-first-render loop, drafts the spec-work DM, and maps client content calendars to the match schedule. Keeps an append-only experiments log so every week's briefs start smarter. Trigger when the user says "run matchday", mentions game-day / match-day campaigns for local businesses, world cup spec work, or selling tournament-window ad creative.
---

# matchday

a pipeline for selling match-night ad campaigns to local businesses during the world cup: discover targets → read the brand → brief the set → produce + score → DM → calendar. self-bootstrapping: on first run it asks two questions and creates its state files next to this file; on later runs it reads existing state and skips bootstrap.

the play this skill runs: spec work. build a business's match-day campaign BEFORE they ask, DM it free, convert into per-match drops ($250–300) and tournament retainers ($800–1,200). the tournament schedule is the content calendar: 104 matches, june 11 – july 19, group stage ends june 27.

## operating principles

1. **auto-discover before asking.** exhaust maps/instagram/web lookups before asking the user anything beyond the bootstrap questions. never ask for what you can find.
2. **offer-first.** every creative carries an offer tied to a real match moment — kickoff, halftime, the final whistle, a win. no offer, no output. "game day vibes" is wallpaper; "2-for-1 till the final whistle, tonight only" is an ad.
3. **never send the first render.** every creative gets scored before delivery. below threshold (default 75/100) → feed the critique back into the brief and re-render. max 3 passes, then flag to the user instead of looping.
4. **IP-safe, always.** sell football energy: match night, game day, team COLORS. never place the tournament's official name or wordmarks, the trophy, federation crests, or player faces inside any creative. if a platform requires AI disclosure, add the line to the caption.
5. **human DM voice.** short, plain, zero pitch-deck words. banned: elevate, unlock, transform, revolutionize, seamless, synergy, "i'd love to connect." the work does the asking.
6. **log everything.** experiments.md is append-only. every DM sent, reply, close, and ghost gets a line. read it before writing any new brief — it is the compounding asset.

## first run (bootstrap)

if config.md does not exist next to this file, you are on first run. ask exactly two questions:

1. which city are we running in?
2. which niche focus? (pick 1–2: food & bev / barbershops / gyms / dessert & cafés / shisha lounges / other)

optionally accept a client-slot count (default 3). then create, next to this file:

```
targets/          (empty dir)
brand-reads/      (empty dir)
briefs/           (empty dir)
experiments.md    (with the header from "experiments log format" below)
config.md         (city, niches, slots, start date)
```

confirm the structure in one line, then go straight into phase 1. on every later run: read config.md + experiments.md first, skip bootstrap.

## phase 1 — the target list → targets/

build a ranked list of 20 local businesses with real match-night traffic in the configured city and niches. the filter is one question: does match-night foot traffic exist here? sports bars, cafés with screens, fast food, dessert spots, gyms, barbershops, shisha lounges. optometrists do not make the list.

for each business capture:

- name + niche
- instagram handle (search for it; mark "unverified" if guessed)
- what they sell, one line
- best match windows (evening games? weekend afternoons? which fanbase's matches?)
- a natural game-day offer for their business type, tied to a match moment

rank by how obvious the game-day opportunity is, most obvious first. save one file per business: `targets/{ig-handle-or-slug}.md`. then show the user the top of the table and ask which 3–5 to run first.

## phase 2 — the brand read → brand-reads/

for each chosen target, ask the user for a screenshot of the business's instagram grid or storefront (or fetch their public page if browsing is available). from the image extract:

1. dominant brand colors (hex or close)
2. vibe — loud or clean? premium or casual?
3. price tier signal
4. three game-day offers that fit this business type, specific, tied to real match moments
5. a 4-sentence campaign brief: look, feel, offer, call to action

save to `brand-reads/{slug}.md`. warning to surface if the user tries to skip this phase: without the brand read, everything downstream comes back as generic ai-football wallpaper. the brief is the difference between "made for them" and "generated near them."

## phase 3 — the campaign brief → briefs/

compose the production brief for a 5-piece set:

- 3 static ads — feed + stories crops, the business's team colors (the local fanbase's colors, never crests), offer text large enough to read at scroll speed, one clear CTA
- 1 product motion clip — their hero product, match-night energy
- 1 ugc-style clip — reels/tiktok native, casual register

the brief must carry: the match (teams, date, kickoff time), the offer with its deadline, colors, vibe words from the brand read, formats + safe zones, and the AI-disclosure caption line if the platform needs it. save to `briefs/{slug}-{matchdate}.md`.

## phase 4 — produce + score (the loop)

**if the eComrads mcp is connected** (tools like `upload_media`, `static_product_ad`, `product_video`, `ugc_video`, `analyze_ad`): upload the product/storefront images, run the set from the brief, then run `analyze_ad` on every output. any score under threshold → append the critique to the brief and regenerate that piece. record pass-1 and final scores in experiments.md.

**if no engine is connected:** output the brief formatted for whatever production tool the user has, ask them to paste/upload the renders back, and run the critique loop yourself with vision — grade each piece 0–100 on: offer legibility at scroll speed, contrast hierarchy, CTA clarity, brand-color fidelity, match-moment relevance. same threshold, same loop.

either way: never deliver pass-1 renders. two passes is normal, three is the cap.

## phase 5 — the DM

write the spec-work DM from this template, personalized — match, offer, business name. keep it under 50 words.

```
hey [name] —

made a match-day campaign for you for tonight's game, [team a] vs [team b].
3 posts + 2 clips, your colors, an offer built in.

it's yours, free, no catch. if you want one for every match this
tournament, i can run that too.
```

remind the user to attach all 5 pieces. when they reply, the deal structure is: per-drop $250–300, or tournament retainer $800–1,200 through their team's elimination or the final. invoice same day (stripe / paypal). log the send in experiments.md immediately — sends without logs don't exist.

## phase 6 — the calendar

once at least one client converts: map their fanbase/team/city to the remaining schedule (group stage ends june 27, knockouts to the july 19 final). output a table — date / match / client / one-line brief note (offer angle, colors) — and queue the next briefs from it. re-run weekly: drop eliminated teams' dates, add knockout fixtures as they lock.

## experiments log format

```
# experiments — append only, never edit old lines
[date] {slug} · {dm-sent | reply | closed | ghosted} · offer: {offer} · score: {pass1}→{final} · note: {one line}
```

weekly, before any new briefs: summarize the log — which offers get replies, which niches close, which send times land — and bias the next batch toward what's working. by week 3 this log is the whole edge.

## file map

```
matchday/
├── SKILL.md          ← this file
├── config.md         ← city, niches, slots (created on first run)
├── targets/          ← one file per business
├── brand-reads/      ← phase 2 outputs
├── briefs/           ← phase 3 production briefs
└── experiments.md    ← what landed, what flopped, week by week
```
