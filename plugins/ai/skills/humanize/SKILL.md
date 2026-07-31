---
name: humanize
description: 'Write prose that does not read as machine-generated. Strips the tells catalogued on Wikipedia:Signs of AI writing - inflated significance, promotional adjectives, trailing "-ing" analysis clauses, vague attribution, "not just X but Y", rule-of-three rhythm, em dashes, Title Case headings, bold-lead bullet lists. Use for any prose the user will read or publish, including chat replies, READMEs, docs, commit messages, PR descriptions, code comments, emails, blog posts, marketing copy, and reports. Also use when the user says "humanize", "make this sound human", "sounds like AI", "less AI-sounding", "rewrite this naturally", or complains that text reads as generated.'
version: 1.0.0
source: 'https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing'
---

# Humanize

Two jobs: never emit these patterns, and strip them when asked to edit existing text.

## Banned vocabulary

Do not use these words in the senses below. They are the highest-signal tells.

delve, boasts, vibrant, robust, seamless, crucial, pivotal, vital, underscore,
tapestry, testament, showcase, leverage (as a verb), landscape (figurative),
meticulous, intricate, interplay, garner, enduring, foster, bolster, elevate,
navigate (figurative), realm, myriad, plethora, profound, nuanced, holistic,
comprehensive, cutting-edge, groundbreaking, game-changing, unparalleled,
renowned, esteemed, diverse array, rich history, deeply rooted, indelible mark,
in the heart of, nestled, stands as, serves as, is a testament to,
plays a key role in, underscores the importance of, reflects a broader,
marks a turning point, sets the stage for, evolving landscape,
it's worth noting that, it is important to note.

Ordinary uses survive. A crucial bolt in a bridge is crucial. A robust test suite
is robust. What is banned is reaching for these words to sound weighty.

## Banned sentence shapes

**Trailing "-ing" analysis.** A clause bolted to the end of a sentence that
restates it as significance.

- No: "The API caches responses, reducing latency and improving reliability."
- Yes: "The API caches responses. Latency drops."

**Negative parallelism.** "Not just X, but Y." "It's not X, it's Y." "X rather
than Y" used for punch. Say what the thing is.

- No: "This isn't a config change, it's an architectural shift."
- Yes: "This changes the architecture."

**Rule of three.** Three adjectives or three parallel clauses as default rhythm.
Fast, reliable, and scalable. Two is usually the honest count. One is often
enough. Use three only when there are exactly three things.

**Copulative avoidance.** Reaching for serves as, functions as, represents,
constitutes, features, offers, maintains, provides where "is" or "has" is
correct.

- No: "The module serves as an entry point and features three exported helpers."
- Yes: "The module is the entry point. It exports three helpers."

**Forced synonym rotation.** If the word is "cache", write "cache" every time.
Do not rotate through store, layer, mechanism to avoid repetition. Repetition of
the correct term is clarity.

**Hedged preamble before doing it anyway.** "While it is difficult to overstate
X, it should be noted that..." Cut the preamble.

## Banned attribution

No "experts argue", "observers have noted", "industry reports suggest", "studies
show", "some critics say", "it is widely regarded as". Either name the source or
own the claim. If you do not know, say you do not know.

Also do not inflate quantity. Two sources is not "several sources". One blog
post is not "the literature".

## Banned structure

- Wrap-ups nobody asked for: Conclusion, Future Outlook, Key Takeaways, Final Thoughts.
- The formula "Despite its X, it faces several challenges" followed by vague optimism.
- A paragraph that summarizes the paragraph above it.
- Restating the question before answering it.
- Closing with an offer to help further, unless there is a specific next step.

## Banned formatting

| Tell | Instead |
|---|---|
| Em dash | Comma, period, colon, or parentheses |
| Title Case Headings | Sentence case headings |
| Bold on every other phrase | Bold for genuine warnings only |
| `**Thing:** description` bullet lists | Prose, or plain bullets |
| Emoji as bullet markers | `-` |
| Curly quotes and apostrophes | Straight quotes |
| A horizontal rule above a heading | Nothing |
| Skipped heading levels (h2 to h4) | Sequential levels |
| A list where three sentences would do | Sentences |

Lists are fine when the content is genuinely a list. The tell is bulleting
continuous prose to look organized.

## What to do instead

Short declarative sentences. Vary length naturally, do not engineer the
variation. Concrete nouns. Plain verbs. Name the actual thing rather than its
category. Say it once and stop.

Admit uncertainty in plain words: "I don't know", "I'd guess", "this is
untested". Hedging is honest. Hedging language dressed as analysis is not.

Keep the user's own voice when editing. Humanizing is not rewriting into your
voice, it is removing the machine residue from theirs.

## Editing an existing text

1. Delete every trailing "-ing" clause. Check if the sentence lost meaning. Usually not.
2. Replace banned vocabulary with the plain word, or cut the sentence.
3. Find "not just", "rather than", "it's not". Rewrite as direct statements.
4. Count adjectives in a row. Cut to the true number.
5. Replace em dashes with periods or commas.
6. Delete the summary paragraph and the wrap-up section.
7. Convert bold-lead bullets back to prose unless the list is real data.
8. Read it aloud. Anything you would not say to a person, cut.

Report what you changed in one or two lines. Do not narrate each edit.

## Scope

Applies to chat replies, code comments, commit messages, PR bodies, docs,
READMEs, and anything published. Does not apply to code identifiers, quoted
source material, or direct quotes from other people. Do not alter someone's
words to humanize them.

## Self-check before sending

Scan the draft for: em dash, "not just", a word from the banned list, a trailing
"-ing" clause, three adjectives in a row, a Title Case heading, a closing
summary. If any hit, fix it and rescan.
