# 5-Gate QA Scorecard — a review gate for solo AI agent workflows

**A plain-Markdown checklist that stops AI-drafted work from going live wrong.**
Five gates. Pass or fail. One fail blocks publishing — no averaging, no "84% is probably fine".

---

## Why this exists

Ask one AI to plan the post, write it, check it and schedule it, and something quiet happens: quality drops. The same mind that wrote the thing is the only one left to approve it. The stale price, the duplicate post, the claim nobody verified — they all sail through, because nothing in the loop ever looked.

The fix isn't a smarter model. It's a slightly better org chart:

| Seat | Job |
|---|---|
| **Planner** | Writes the brief: sources, scope, acceptance criteria |
| **Builder** | Makes the thing |
| **Reviewer** | Tries to break it — runs the five gates in a *fresh* session |
| **Publisher** | Ships it once and logs it |

One model can sit in all four seats — just not two at the same time. The Reviewer must never be the same session that built the item.

## The five gates

| Gate | Question | Fails when |
|---|---|---|
| **1 · Fact** | Is every claim true *right now*? | A number, date, price or link came from memory instead of a live check |
| **2 · Tone** | Does it sound like the owner, not a machine? | Filler openers, hype, stock phrases, internal jargon |
| **3 · Assets** | Are the files current, owned and in the right place? | Right file name from three versions ago; wrong licence; dead link |
| **4 · Legal & AI Disclosure** | Is the disclosure honest and the data clean? | Missing required label, inaccurate AI credit, exposed personal data |
| **5 · Live Verify** | Does it still hold in the real world? | Broken layout, posted twice, time zone wrong, no rollback step |

Each gate is Pass or Fail. A single Fail blocks publishing. No averaging, no score out of 100.

## One failure that made the rule

A short promo went out with last quarter's price on it. The file name was right, the deck had been updated, the price had changed — and the image pulled into the post was the cached copy from the old folder. Nobody caught it, because the only reviewer was the same agent that had picked the image; to it, the file matched the name. A customer pointed it out in the comments.

The fix wasn't a smarter model. It was one line in Gate 3: **if the date isn't on the file, it isn't current.**

## How to use it (copy-paste, 2 minutes)

1. Open [`03_qa_scorecard.md`](./03_qa_scorecard.md) — it's plain Markdown, so it works in Notion, Obsidian, Google Docs, Word or any text editor.
2. Paste it into a **fresh** AI chat session (not the one that built the item) or hand it to a second agent.
3. Fill the header: item under review, brief ID, reviewer, date/time.
4. Walk Gate 1 → Gate 5. Tick each box, write the evidence or note, mark each gate PASS or FAIL.
5. Any FAIL is a blocking issue. List the required fixes and the gates that must be re-run.
6. Attach the filled copy to the brief and publish only when every gate passes.

Works with ChatGPT, Claude, or whatever model you already use. No server, no subscription, no dashboard.

## What's in this repo

- [`03_qa_scorecard.md`](./03_qa_scorecard.md) — the blank 5-Gate QA Scorecard (the same file given away as the free sample)
- [`LICENSE`](./LICENSE) — MIT, for the scorecard template in this repo

## Get the full kit

The scorecard is one of five templates in the full kit — an 18-page guide plus Role Charter, Handoff Brief, QA Scorecard, Daily Ops Log and Incident Postmortem.

- **Free Sample ($0+)** — 2-page 5-Gate Scorecard PDF + the blank Markdown file:
  https://soloopskit.gumroad.com/l/5-gate-qa-scorecard
- **Full 18-page Kit + 5 templates ($9 launch with code `LAUNCH9`)** — regular price $15:
  https://soloopskit.gumroad.com/l/solo-ai-ops-kit?code=LAUNCH9

---

*The scorecard is a practical checklist, not legal advice. Check the rules of the platforms you publish on.*
