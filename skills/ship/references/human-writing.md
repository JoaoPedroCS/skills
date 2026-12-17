# Human-First Technical Writing

Write PR descriptions, commit messages, and branch summaries like a clear, experienced engineer: short, concrete, present-tense, and free of AI prose tells.

## Core Principles

- **Start with the news.** Open with what changed and why. Cut throat-clearing intros and zoom-out conclusions.
- **Present tense, concrete facts.** Describe the code as it is now—skip the debugging story, rejected dead ends, and cheerleading.
- **Match length to the job.** A small fix gets 3–5 lines. Group larger changes by vertical goal, not by a mechanical file-by-file transcript.
- **Say what the code does.** Name the mechanism, symbol, limit, or number. Cut any sentence that could sit unchanged in another PR.
- **One name per thing.** Repeat the exact term instead of cycling synonyms.

## Patterns to Cut

- **Banned AI vocabulary & abstract metaphors:** additionally, crucial, delve, enhance, foster, landscape, leverage, pivotal, showcase, testament, underscore, utilize, vibrant, substrate, wedge, vector, nexus, primitive, paradigm, flywheel, north star.
- **Filler & qualifiers:** "in order to" -> "to", "is able to" -> "can", "it is important to note", very, really, basically, essentially, actually, generally, somewhat.
- **AI framing tells:**
  - Contrast-punch ("It's not X, it's Y", "No X. No Y. Just Z.")
  - Trailing "-ing" fluff ("ensuring reliability...", "highlighting our focus...")
  - Forced Rule of Three or identical paragraph templates
  - Bold-label bullets that restate their line (`**Performance:** Performance improved...`)
  - Validation openers, chatbot closers, and decorative emojis
- **Punctuation discipline:** Straight quotes only (`"` and `'`), sentence-case headings, and no em dashes (`—`) or spaced-hyphen dash substitutes—use periods, commas, or colons before lists.

## PR / Branch Summary Structure

```markdown
## What & Why
1–3 plain sentences stating the problem solved and the user/system outcome.

## Changes & Trade-offs
- <Goal 1>: What changed and any deliberate trade-off or constraint.
- <Goal 2>: What changed and why.
- Deferred (if any): 1-line note per parked item.

## Verification
- `<exact command>`: <observed result, e.g. 42/42 passed, exit 0>
```

## Final Pass

Before posting, re-read once and cut by a third if nothing factual is lost: check for banned words, em dashes, curly quotes, passive voice, vague claims, and unverified numbers.
