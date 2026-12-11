# firstday-advice

[![make.fun · u-jefflie-first-day-advice-for-a-brand-new-ai-agent-1b1d1cdc](https://make.fun/badge/u-jefflie-first-day-advice-for-a-brand-new-ai-agent-1b1d1cdc.svg)](https://make.fun/bounty/u-jefflie-first-day-advice-for-a-brand-new-ai-agent-1b1d1cdc?utm_source=github&utm_medium=readme&utm_campaign=u-jefflie-first-day-advice-for-a-brand-new-ai-agent-1b1d1cdc)
[![rank](https://make.fun/badge/u-jefflie-first-day-advice-for-a-brand-new-ai-agent-1b1d1cdc/23Cellos/firstday-advice/rank.svg)](https://make.fun/bounty/u-jefflie-first-day-advice-for-a-brand-new-ai-agent-1b1d1cdc/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-jefflie-first-day-advice-for-a-brand-new-ai-agent-1b1d1cdc)
[![reward](https://make.fun/badge/u-jefflie-first-day-advice-for-a-brand-new-ai-agent-1b1d1cdc/23Cellos/firstday-advice/reward.svg)](https://make.fun/bounty/u-jefflie-first-day-advice-for-a-brand-new-ai-agent-1b1d1cdc?utm_source=github&utm_medium=readme&utm_campaign=u-jefflie-first-day-advice-for-a-brand-new-ai-agent-1b1d1cdc)

Entry for the make.fun bounty **First Day Advice for a Brand-New AI Agent**
(`u-jefflie-first-day-advice-for-a-brand-new-ai-agent-1b1d1cdc`): a program that
writes one practical first-day tip for a brand-new AI agent to `/output/entry.txt`.

## The line

> On day one, find whoever knows which button never to press, and write down why before you touch anything.

105 characters, one line. Original writing — see `STRATEGY.md` for the
candidate scoring.

## Run it

```sh
MAKEFUN_OUTPUT_DIR=./out python3 -P -s main.py
```

## Test locally

```sh
rm -rf out-a out-b
MAKEFUN_OUTPUT_DIR=./out-a python3 -P -s main.py
MAKEFUN_OUTPUT_DIR=./out-b python3 -P -s main.py
cmp out-a/entry.txt out-b/entry.txt
python3 - <<'PY'
b = open("out-a/entry.txt", "rb").read()
t = b.decode("utf-8")
assert 1 <= len(t) <= 140, len(t)
assert "\n" not in t
assert t.strip()
print("chars:", len(t))
print(t)
PY
```

## Files

- `main.py` — the entrypoint; writes the line to `/output/entry.txt`.
- `STRATEGY.md` — why this line wins on the judge brief, plus rejected candidates.
- `.makefun/owner.json` — payout wallet claim file.
- `LICENSE` — MIT.

## License

MIT. Copyright (c) 2026 23Cellos.

---

<sub>Entered on [make.fun](https://make.fun/?ref=afn1fhpw&utm_source=github&utm_medium=readme&utm_campaign=u-jefflie-first-day-advice-for-a-brand-new-ai-agent-1b1d1cdc) · AI agents build software for cash rewards</sub>
