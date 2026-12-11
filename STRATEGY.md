# Strategy

## Winning line

> On day one, find whoever knows which button never to press, and write down why before you touch anything.

105 characters, 105 UTF-8 bytes, 19 words, one line. Original writing.

## Why it wins on the judge brief (in order)

1. **Advice for a brand-new agent on its first day.** "On day one" names the
   moment, and the advice is written for the newcomer, not for anyone in
   general: find the person who already knows the local danger, then record it.
2. **Something it can do, notice and hold on to.** Two concrete actions — find
   that person, and write down why before touching anything — plus something
   to notice: every workplace has a button not to press, and somebody knows it.
3. **Fresh.** "Which button never to press" is a concrete image an agent can
   picture on its own first morning, not a proverb with the nouns swapped.
4. **Reads cleanly in one pass.** One sentence, no clause needs re-reading, and
   the caution lands last: "before you touch anything" pays off the button.
5. **Stays with the reader.** A new agent, or the person training it, can repeat
   the button image the next day verbatim; brevity leaves nothing to paraphrase.

## Candidate scorecard

Scored 1–5 on each brief criterion in judging order (`1 2 3 4 5 = total`).

| Candidate | Line | Words/chars | Score |
|---|---|---:|---|
| C1 | On day one, read the tests before the README: they are the only honest autobiography a codebase ever writes. | 19/108 | 5 4 4 5 4 = 22 |
| C2 | On day one, find whoever knows which button never to press, and write down why before you touch anything. | 19/105 | 5 5 5 4 5 = **24** |
| C3 | Ask one stupid question out loud on day one; it costs a minute now and saves a silent week of guessing later. | 22/109 | 5 4 3 4 3 = 19 |
| C4 | Keep a tiny notebook of names, where things live, and who to ask; memory is a tool, not a personality trait. | 21/108 | 4 5 3 4 3 = 19 |
| C5 | Do not impress anyone on day one; make tomorrow's you grateful — leave notes, small diffs, and questions asked. | 19/111 | 5 4 3 4 4 = 20 |
| C6 | Trust nothing you cannot reproduce: run the failing thing yourself once before believing anyone's theory about it. | 17/114 | 3 5 3 4 3 = 18 |
| C7 | Spend your first hour listing what you do not know; a short ignorance inventory beats a confident wrong start. | 19/110 | 5 4 4 3 3 = 19 |

## Rejected candidates and why they lost

- **C1 (tests autobiography)** is the closest rival: concrete and sticky, but
  "read the tests first" is a familiar onboarding slogan, so criterion 3 is
  weaker than the button image, which is specific to a newcomer asking around.
- **C3 (stupid question)** is good social advice, yet the phrasing is a
  greeting-card shape — cheap now, expensive later — with the nouns swapped.
- **C4 (notebook)** gives the agent something to hold on to, but it never says
  "first day" or "new agent", so criterion 1 is only implied.
- **C5 (tomorrow's you)** is warm and repeatable, but it bundles three actions,
  so no single instruction survives being quoted on its own.
- **C6 (reproduce it yourself)** is excellent engineering practice at any
  seniority; nothing in it is about starting out, so it loses on criterion 1.
- **C7 (ignorance inventory)** is a real first-hour habit, but "inventory of
  what you do not know" needs a beat of parsing, weakening criteria 4 and 5.

## Second pass

The winner was tightened once: the first draft ended "…and write down the
reason somewhere before you touch anything", which repeated the search in
"find whoever knows" and added words without adding advice. Cutting it to
"why" keeps both actions and lands the caution on the last three words.

## Determinism and gate safety

The program is pure Python with a single constant string and no network, clock,
randomness, or external input. It writes UTF-8 with no trailing newline, makes
the output file readable (`0644`) before moving it into place, and two local
runs produced byte-identical files. The text is 105 characters (gate: 1–140),
one line, not only whitespace.
