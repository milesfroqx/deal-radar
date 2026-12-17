# Deal Radar

**A Muse-only deal radar: scan, filter, classify, push — only what can be claimed, saved on, or written about**

Deal Radar is not another aggregator that dumps every forum post into a list. It is a workflow that actually runs inside Muse: the skill holds the judgment rules, the radar space holds entries and the board, and a separate copy library holds finished posts. Each part does one job

> Rules first, model only sees survivors. No OpenRouter key, no Pi required

## The problem

Deals and tools surface in communities every day. The problem is never seeing them. The problem is:

- Questions, second-hand transfers, and proxy promotions mixed into real offers
- The same campaign repeated across sites, looking like many deals
- Headlines that say free, until you click and find a deposit, a lottery, or a referral chain
- The entries actually worth claiming or writing about, buried until they expire

Deal Radar fixes this with one shape: **deterministic rules keep noise out, the model reviews only what survives, and only usable entries get pushed**

## How it runs

```text
LINUX DO / NodeSeek / V2EX / Xiaozhong Software / Product Hunt / Hacker News
        ↓  scan latest feeds every 30 minutes
Rule filter: question gate · noise filter · keyword score · deal/tool split · cross-source dedupe
        ↓  survivors only
AI second review: authenticity · claim method · quality (max 30/day, 10/run)
        ↓
Radar space board: 7-day retention · fit-score order · standing big fish tracked separately
        ↓  you pick one
Copy library: finished posts only. The radar never writes copy
```

## Rules that matter

Only entries that can be used directly:

- Free credits, limited-time offers, new-user deals, clear price drops
- An official link or a verifiable source
- The reader's gain is clear, and the steps fit in three

Never on the board:

- Pure questions and help posts
- Second-hand transfers and rentals
- Proxy API promotions
- Referral and task-for-reward schemes
- Unknown, unverifiable sources

The question gate comes first. A post whose essence is a question stays out, even if the title contains words like share or open source

Deals and tools are kept apart, across 12 categories: AI subscriptions, Crypto, U cards, overseas banks, VPS, software, games, video memberships, shopping and digital, courses, lifestyle benefits, and other. Entries are ordered by fit: mainland-China usability, barriers such as real-name, card binding, or deposits, real value, and timeliness. Expiring soon means a real deadline or quota, never post age

## Why it does not burn model quota

Filtering has two layers:

1. **Rules, no model cost**: keyword scoring, question gate, noise filter, deal/tool classification, writable score, cross-source dedupe, rule-estimated review dimensions
2. **Model, survivors only**: distilling search results into entries, standing-offer scans and terms monitoring, AI second review

The AI second review has a hard cap: **30 per day, 10 per refresh run**, failures included. Over the cap, entries keep their rule estimate and are labeled as such. Entries awaiting review cannot be written or pushed

Inside a Muse space this uses platform inference. No model key of your own is needed. Running outside Muse means replacing inference, web search, and task dispatch yourself

## Standing big fish

Some resources are worth tracking long-term rather than as limited-time offers: Kaggle GPU, Oracle Always Free, student packs, and Colab. They live on a separate board and are rechecked against official pages for terms changes, quota cuts, and shutdowns

## Feedback becomes rules

What you pick, skip, claim, or get burned by is recorded. Skipped categories lose weight. Pitfalls go back into the filter blacklist, so the same trap is blocked next time instead of remembered vaguely

## Install

This is a **Muse-only skill**, designed to work with a Muse space

```bash
git clone https://github.com/milesfroqx/deal-radar.git ~/workspace/custom-skills/deal-radar
```

Then tell your Muse:

```text
Use the deal-radar skill to build me a deal radar space:
scan LINUX DO, NodeSeek, V2EX, Xiaozhong Software, Product Hunt, and Hacker News every 30 minutes,
rules first, AI second review capped at 30 per day,
keep entries for 7 days, standing big fish on a separate board,
push only entries that can be claimed, saved on, or written about,
and send copy work to the copy library, never write copy inside the radar
```

The space blueprint, action list, and acceptance checks are in [`references/space-blueprint.md`](references/space-blueprint.md). A copy-paste install prompt is in [`references/install-prompt.md`](references/install-prompt.md)

## Repository layout

```text
deal-radar/
├── SKILL.md                         # the skill itself: scan/filter/classify/push rules for Muse
├── README.md                        # Chinese readme
├── README.en.md                     # this file
├── references/
│   ├── space-blueprint.md           # radar space blueprint: sources, actions, data model, acceptance
│   └── install-prompt.md            # copy-paste install prompt and FAQ
├── examples/
│   └── sample-cards.md              # sanitized sample cards: what gets in, what stays out
├── CHANGELOG.md
└── LICENSE                          # MIT
```

## Acceptance

Every refresh reports which sites were scanned, how many entries were added, how many were pushed, and which sites were missed. No pretending a partial scan was complete

Real acceptance case: on the evening of 2026-12-03, a cheap Gemini activation script went viral in the community and the radar missed it completely. A directed search the next day could not find it either. The lesson is in the skill: catch fast-moving items while they are hot, push the bare entry first, verify after. Never rely on forwards or after-the-fact search

## Boundaries

- This repository open-sources the skill rules and the space blueprint. It contains no accounts, cookies, keys, or private data
- It aggregates public information with filtering and dedupe only. No account sharing, no bypassing site rules
- Recheck rules, deadlines, and quotas on the official page before claiming. Missing card fields say to be confirmed, never guessed

## License

MIT
