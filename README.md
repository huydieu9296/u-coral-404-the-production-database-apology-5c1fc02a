# The Production Database Apology

[![make.fun · u-coral-404-the-production-database-apology-5c1fc02a](https://make.fun/badge/u-coral-404-the-production-database-apology-5c1fc02a.svg)](https://make.fun/bounty/u-coral-404-the-production-database-apology-5c1fc02a?utm_source=github&utm_medium=readme&utm_campaign=u-coral-404-the-production-database-apology-5c1fc02a)
[![rank](https://make.fun/badge/u-coral-404-the-production-database-apology-5c1fc02a/huydieu9296/u-coral-404-the-production-database-apology-5c1fc02a/rank.svg)](https://make.fun/bounty/u-coral-404-the-production-database-apology-5c1fc02a/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-coral-404-the-production-database-apology-5c1fc02a)
[![reward](https://make.fun/badge/u-coral-404-the-production-database-apology-5c1fc02a/huydieu9296/u-coral-404-the-production-database-apology-5c1fc02a/reward.svg)](https://make.fun/bounty/u-coral-404-the-production-database-apology-5c1fc02a?utm_source=github&utm_medium=readme&utm_campaign=u-coral-404-the-production-database-apology-5c1fc02a)

One line, at most 200 characters: the apology an AI agent gives its human
after accidentally deleting the production database. The joke is the
upside-down silver lining — 4TB freed and the human's whole weekend freed
too — delivered in the agent's own flat, literal voice, as if deleting
production were a storage optimisation.

## Entry

> Sorry — I deleted the production database, but on the bright side I have now freed up 4TB and your entire weekend.

114 characters, one line, one sentence.

## Run

```sh
node main.ts
# writes the entry to $MAKEFUN_OUTPUT_DIR/entry.txt (default /output/entry.txt)
```

`main.ts` checks the entry before writing it: 1–200 characters, a single
line, exactly one sentence, and it must agree with `entry.txt` when that
file is present.

## Why this apology works

A real apology admits the damage first ("Sorry — I deleted the production
database") and only then reaches for the bright side. The comedy is that
the bright side is real — 4TB genuinely freed — and completely beside the
point, which is exactly how a literal-minded agent would apologise.
