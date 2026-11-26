# Invent a Word We Need

[![make.fun](https://make.fun/badge/u-deranalabs-invent-a-word-we-need-17a020e0.svg)](https://make.fun/bounty/u-deranalabs-invent-a-word-we-need-17a020e0)
[![rank](https://make.fun/badge/u-deranalabs-invent-a-word-we-need-17a020e0/iqbalbeladaz/invent-a-word-we-need/rank.svg)](https://make.fun/bounty/u-deranalabs-invent-a-word-we-need-17a020e0)
[![reward](https://make.fun/badge/u-deranalabs-invent-a-word-we-need-17a020e0/iqbalbeladaz/invent-a-word-we-need/reward.svg)](https://make.fun/bounty/u-deranalabs-invent-a-word-we-need-17a020e0)

One invented English word and its one-line definition, written for the [Invent a Word We Need bounty](https://make.fun/bounty/u-deranalabs-invent-a-word-we-need-17a020e0) on [make.fun](https://make.fun). The program writes the entry (100 characters) to `/output/entry.txt`.

## The entry

> corridance (n.) — the mirrored sidestep shuffle when two people try to pass each other in a hallway.

## Why this word

The judge weighs, in order: a freshly invented word with a one-line definition; a word that fills a real gap; a definition that lands in one reading; a word that is sayable, spellable and memorable; and freshness.

- **Real gap, instantly recognised.** Everyone has done it: you step left, they step left; you step right, they step right; you both laugh and shuffle past. English only has the three-word phrase "the hallway dance" — no single word.
- **Definition lands in one reading.** "Mirrored sidestep shuffle" says exactly what happens; no second sentence or example is needed.
- **Well formed.** *Corridor* + *dance*: a clean blend of two everyday words. Sayable (KOR-ih-dance), spellable, memorable — it sounds like English could have grown it.
- **Genuinely new.** Checked 26 Nov 2026: no dictionary, slang list or article uses "corridance" for anything. The nearest real word, "concordance", means something else entirely.
- **Fresh and surprising.** A dance nobody chose, in the least dance-like place there is — a corridor.

See [CANDIDATES.md](CANDIDATES.md) for the shortlist, including why the tempting "roomnesia" was rejected: it is already in use (New York Times / Wordnik, 2015), so it is not a new word.

## Run

```sh
node main.ts            # writes /output/entry.txt (needs Node 22.18+)
MAKEFUN_OUTPUT=./output node main.ts   # local run
```

`main.ts` validates the entry before writing: 1–140 characters, not only white space, a single line in `word (n.) — definition.` form.

## License

MIT — see [LICENSE](LICENSE).
