# Tinkering with Deep Rough

The whole game lives in `index.html`. Everything below is a plain-text edit.

## Edit and test

- **In the browser, no install:** open the repo on GitHub and press `.`. VS Code opens in your browser at github.dev. Edit, then use the Source Control tab to commit.
- **Quick single edit:** open a file on GitHub and click the pencil icon.
- **On your computer:** download the repo (Code → Download ZIP, or `git clone`). Double-click `deep-rough/index.html` and it opens in your browser. Edit it in any text editor, save, and refresh the page.

**Tip:** if old scores get in the way while testing, open the browser console (F12) and run `localStorage.clear()`, then refresh.

## Where things are (search `index.html` for these)

| To change… | Search for | Notes |
|---|---|---|
| The questions | `const HOLES` | One `{ ... }` block per hole |
| Shot clock | `CLOCK_SECS` | Seconds per hole (default 20) |
| Mulligan time | `MULLIGAN_SECS` | Default 12 |
| Strokes per rarity tier | `TIER_DELTA` | `[2, 1, 0, -1, -2]` = most common → rarest |
| Penalty for wrong answers | `FAIL_DELTA` | Par + this (default 3) |
| Funny messages | `const QUIPS` | Lists of lines per result |
| End-of-round verdicts | `function verdictFor` | Score thresholds and text |
| Colors | `:root {` | Near the top of the file |
| Par-3 / par-5 mix per course | `const [n3, n5]` | How many of each per day |
| "Course #1" start date | `const EPOCH` | Month is 0-based (11 = December) |

## Adding a hole

Copy an existing hole and change it:

```js
{ id: 'ryder-winners', par: 4, people: true,
  prompt: 'Name a European Ryder Cup player',
  note: 'Any year',
  tiers: [
    'Rory McIlroy=rory|Seve Ballesteros=seve',   // everyone says these   → par +2
    'Sergio Garcia|Ian Poulter',                  // common                → par +1
    'Lee Westwood|Colin Montgomerie=monty',       // uncommon              → par
    'Paul Casey|Thomas Pieters',                  // rare                  → par −1
    'Philip Walton|Howard Clark'                  // very rare             → par −2
  ],
  hazards: {
    'Tiger Woods=tiger': 'Wrong team!'
  } },
```

Rules:
- `id` must be unique.
- `par` is 3, 4 or 5. Narrow questions are par 3, wide-open ones are par 5.
- Separate answers with `|`. Add other accepted spellings after `=`, separated by commas.
- `people: true` also accepts a player's last name alone when it's unique.
- There are always 5 tiers. Use `''` for an empty tier.
- `hazards` are tempting wrong answers, each with a message.
- Put a `,` after each hole's closing `}`.
- A name with an apostrophe (O'Meara) needs double quotes around that whole tier string.

The pool needs at least 5 par 3s, 5 par 5s and 10 par 4s for daily courses to work.

## After changing anything

Open `sw.js` and bump `VERSION` (for example `deeprough-v1` → `deeprough-v2`). Otherwise people who installed the app keep the old copy.

If the page goes blank, a comma or quote is usually missing. Press F12 and look at the Console tab, which shows the line number.
