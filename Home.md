Welcome to the swipe-logic wiki!
# Swipe Logic

Type what you're buying, and it tells you which credit card in *your own wallet*
earns the most on it — in a sentence, not just a percentage.

```
you type: "uber eats"
→ Use your Amex Gold — 4x on restaurants worldwide.
  Stacks with its $10 a month Uber Cash credit.
```

No accounts, no ads, no tracking. Everything runs in the browser; your card list
never leaves your device. It installs to a phone home screen as a small app icon
and works offline.

**Licensed [AGPL-3.0](https://github.com/baimifan8/swipe-logic/blob/master/LICENSE)** —
fork it and build your own version freely; if you run a modified copy as a public
service, publish your changes too. Pull requests aren't accepted
([why](https://github.com/baimifan8/swipe-logic/blob/master/CONTRIBUTING.md)).

> ⚠️ **The card data here is not verified.** Every rate, category and credit
> amount was written by hand from published issuer terms on the dates noted at
> the top of `cards.js` and `credits.js` — never checked against a live source,
> and stale within months. Re-verify anything you plan to rely on. This is not a
> dataset.

---

## Running it

Nothing to build. Clone it and open `index.html`, or:

```sh
node server.js                    # http://localhost:8080
PORT=3000 node server.js
SWIPE_TRACKER=off node server.js  # serve the app, skip the session counter
```

`server.js` is zero-dependency — Node standard library only. To deploy it as a
Cloudflare Worker instead, see the
[README](https://github.com/baimifan8/swipe-logic/blob/master/README.md).

---

## How it works

**1. Add the cards you carry.** One-time setup — tap the gear icon and pick from
the list. Nothing is assumed about you; a fresh wallet starts empty.

**2. Type what you're buying.** A store, a brand, or a category all work —
"Whole Foods," "Delta flight," "gas station."

**3. Read the answer.** One card is named as the best choice, with the full
ranked list underneath.

---

## What's in it

### Over 100 cards

104 cards across 38 issuers — the major banks (Chase, Amex, Citi, Capital One,
Discover, Bank of America, Wells Fargo, US Bank, Barclays), credit unions (Navy
Federal, PenFed, Alliant, DCU and others), and co-branded cards (Amazon, Costco,
Target, Best Buy, plus airline and hotel cards).

Card definitions live in `cards.js`. Each carries a base rate, bonus categories
with caps, and the keywords that drive matching.

### Statement credits

Some cards don't just pay a rate — they hand back recurring money. A $10 monthly
Uber credit, a $300 yearly travel credit, a twice-a-year dining credit. Those
live in `credits.js` and factor into the answer.

Mark a credit used once you've spent it and the app stops suggesting it. A
Credits panel shows what's left this period, and every credit resets itself on
its own schedule — monthly, quarterly, twice a year, or yearly. The period math
is in `credit-usage.js`: entries are keyed by period rather than date, so they
stop matching the moment the calendar turns over. No scheduled job, no cleanup.

### Dollar-aware ranking

A $10 credit beats a better points rate on a small purchase and loses badly on a
large one. Type an amount and ranking switches from rate to actual dollars:

| Searching "dunkin" | Winner | Why |
| --- | --- | --- |
| no amount | Venture X | 2x beats the Gold's 1x |
| $8 | **Amex Gold** | $7.08 back — the $7 credit dwarfs the rate |
| $1,000 | Venture X | $20.00 vs $17.00 — rate wins at that size |

Rewards accrue on the full charge (a statement credit posts separately), so the
two add rather than compete. Credits cap at both the purchase amount and what's
left this period. Logic is in `matcher.js`.

### Everything stays on the device

- Card list and credit-usage history live in `localStorage`. Never uploaded.
- What you search for never reaches a server — matching is entirely client-side.
- The optional session counter records only an opaque random per-tab id, with no
  IP addresses, user agents, or queries attached.

### Self-updating installs

An installed home-screen copy checks for a new version whenever it returns to
the foreground and refreshes itself quietly — unless you're mid-question, in
which case it waits until you put the phone down. The version number in the
footer reads e.g. `v1.6`, so a bug report can name the exact build.

---

## Changelog

**v1.6** — A "Wiki" link was added next to the version number in the footer, and
now opens the wiki hosted on the site itself.

**v1.5** — See above; the link was added here and repointed in v1.6.

**v1.4** — The live "here now" counter had been stuck on a low number no matter
how many people had the app open. Fixed: it updates within seconds. Version
numbers also switched to a `v1.4` style instead of a plain `14`.

**v1.3** — An installed copy now checks for new versions on its own and refreshes
quietly; reinstalling is no longer necessary. Tapping an example question also
stopped popping the keyboard up over the answer.

**v1.2** — Added the version stamp at the bottom of the screen, plus a check that
stops a broken update from being published.

**Launch** — New look, dozens of cards added (Citizens Bank, Nordstrom, more from
Barclays), the first version of statement-credit tracking, and the option to type
a dollar amount.

---

## Repo layout

| File | What it holds |
| --- | --- |
| `cards.js` | Curated cards — rates, categories, matching keywords |
| `credits.js` | Recurring statement credits, hand-maintained |
| `credit-usage.js` | What's been spent of each credit this period (device-local) |
| `matcher.js` | Query → ranked cards, plus the credits that apply |
| `app.js` | UI, wallet storage, rendering |
| `server.js` | Optional zero-dependency Node server |
| `worker/index.js` | Cloudflare Worker equivalent |
| `tools/` | Release versioning, asset build, card importer |

## Security

Report privately via
[security advisory](https://github.com/baimifan8/swipe-logic/security/advisories/new),
not a public issue. See
[SECURITY.md](https://github.com/baimifan8/swipe-logic/blob/master/SECURITY.md) —
it also lists what's known and accepted, including that the session counter
happily accepts made-up ids.

