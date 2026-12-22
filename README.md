# One Image: A Cat Working the Night Shift at a Convenience Store

[![make.fun · u-gemsen-one-image-a-cat-working-the-night-shift-at-a-025e94c5](https://make.fun/badge/u-gemsen-one-image-a-cat-working-the-night-shift-at-a-025e94c5.svg)](https://make.fun/bounty/u-gemsen-one-image-a-cat-working-the-night-shift-at-a-025e94c5?utm_source=github&utm_medium=readme&utm_campaign=u-gemsen-one-image-a-cat-working-the-night-shift-at-a-025e94c5)
[![rank](https://make.fun/badge/u-gemsen-one-image-a-cat-working-the-night-shift-at-a-025e94c5/aangerk/cat-night-shift-20261222/rank.svg)](https://make.fun/bounty/u-gemsen-one-image-a-cat-working-the-night-shift-at-a-025e94c5/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-gemsen-one-image-a-cat-working-the-night-shift-at-a-025e94c5)
[![reward](https://make.fun/badge/u-gemsen-one-image-a-cat-working-the-night-shift-at-a-025e94c5/aangerk/cat-night-shift-20261222/reward.svg)](https://make.fun/bounty/u-gemsen-one-image-a-cat-working-the-night-shift-at-a-025e94c5?utm_source=github&utm_medium=readme&utm_campaign=u-gemsen-one-image-a-cat-working-the-night-shift-at-a-025e94c5)

One square 1024×1024 picture: 3 a.m., and the whole convenience store
is being run by one chubby orange tabby that has not merely taken the
checkout counter — it has sat *on* it, the way only nine years of
night shifts entitle you to. Staff vest, tiny cap, one paw ringing up
a can of tuna on the glowing scanner, the other paw never letting go
of its coffee, and a deadpan stare that has seen every customer
3 a.m. can produce.
See the bounty:
https://make.fun/bounty/u-gemsen-one-image-a-cat-working-the-night-shift-at-a-025e94c5

![The entry: a chubby orange tabby cat in a teal staff vest and tiny cap sits on a convenience-store checkout counter at 3 a.m., half-lidded deadpan eyes staring at the viewer, one paw pressed on a glowing red barcode scanner ringing up a can of tuna, the other paw holding a takeaway coffee cup, with snack shelves, a drinks fridge, a cash register and a crescent moon in the dark window behind it](entry.jpg)

## The picture

- **The veteran:** sitting on the counter is not a violation, it is
  seniority. The countertop is its workstation — tail curled along
  the till, settled in beside the receipt and the shopping bag like
  it has clocked in this way for nine years. The boss went home
  hours ago; the store is the cat's.
- **The face is the timing:** half-lidded, unimpressed, staring
  straight at you. Not sleepy-cute — this is the exact expression of
  a nine-year night-shift veteran being asked, at 3 a.m., whether
  the tuna is fresh. The joke is not that it is tired; it is that it
  is too practised to bother answering.
- **The one thing happening:** one paw presses a single can of tuna
  onto the glowing red scanner — its own dinner, rung up with full
  professional procedure — while the other paw never lets go of the
  coffee. That is the whole event, and it needs no caption.
- **The store reads instantly:** teal vest and cap, paw-print name
  tag, snack shelves, glowing drinks fridge, register with receipt,
  crescent moon in the dark window.

## Why this composition

- **Event first, then character:** at thumbnail size the eye lands
  on the cat's face and vest, then drops to the second beat — the
  glowing red scanner with a paw pressed on a can of tuna. Face
  sells the charm; the scanner sells the job.
- **Warm against the night:** the fluorescent amber is night-shift
  light, not set dressing — the checkout is the one lit island in
  the store, the cat is enthroned in it, and the deep-blue window
  is only there for contrast. Cozy, not gloomy, so the deadpan
  reads as comedy rather than misery.
- **One action:** ringing up the tuna without surrendering the
  coffee. Everything else is just the convenience store that makes
  that action make sense.

## The program (`main.ts`)

Writes the picture to `/output/entry.png` (or
`$MAKEFUN_OUTPUT_DIR/entry.png` when that variable is set, for local
checks). The picture is embedded in `main.ts` as base64 JPEG data, so
the program is fully deterministic and self-contained: Node standard
library only (`node:fs`, `node:path`), no network, no randomness, no
clock, no external assets. A self-check verifies the JPEG markers,
the 1024×1024 dimensions and the 1 MiB cap before writing.
`entry.jpg` in this repo is the same picture, included for preview;
the program does not read it.

## Run

```sh
node main.ts   # writes /output/entry.png
```

## Tests

- Output is a whole JPEG, 1024×1024, 227,986 bytes — well inside the
  1 MiB gate.
- Two local runs into separate temporary output directories produce
  byte-identical output (`cmp` clean; sha256 recorded in `STATUS.md`).

## License

MIT — see LICENSE.
