# Getting names right

Your STT engine has never seen "Bett-Lightstrip". Murdock has: the Home
Assistant registry tells it exactly which names exist. Four mechanisms use
that knowledge, in this order.

| Stage | When | Works with |
|---|---|---|
| 1. Bias prompt | before transcription | OpenAI-compatible backends only |
| 2. Correction dictionary | after transcription, exact rules | every backend |
| 3. **Automatic name correction** | after transcription, fuzzy | every backend |
| 4. Dual-transcript merge | after transcription, two engines | needs a shadow engine |

All of them are off by default and configured under *Settings →
Transcription → STT backend*.

## 1. Bias prompt — the weakest link, know its limits

Terms are handed to the engine *before* it transcribes, so it can
recognise custom names at the source. That only works where the API has a
prompt field:

| Backend | Prompt sent? |
|---|---|
| **upstream** (Wyoming, the default) | ✗ no prompt field exists |
| **voxtral** | ✗ Mistral doesn't document one |
| **openrouter** | ✗ its request shape has no place for it |
| openai / groq / speaches | ✓ |

Before 0.8.3 this was the *main* use of the mirrored vocabulary, which
means on a default install it did nothing at all. The Web UI now says so
explicitly when the active backend ignores the prompt.

The list is capped at **25 mirrored terms**, because a long list makes the
engine hallucinate those names into noisy audio. Your own terms are never
capped.

### Picking which 25

*Settings → Transcription → STT backend → Transcript quality* shows every
mirrored term as a chip:

- **Red chips** are your own terms — always sent. Add one with the input
  field, remove it with the ×.
- **Blue chips** are mirrored from Home Assistant and **clickable**:
  filled = sent, outlined = not sent.
- Touching any blue chip switches from *automatic* (first 25 by priority)
  to *hand-picked*. **Automatic selection** returns to the default.

The counter shows how many are in play, and the collapsible block shows
the exact prompt that goes out.

## 2. Correction dictionary — exact and deterministic

One rule per line:

```
fehlende Lichter -> Fehenlichter     # replaces
Bad-Lightstrip ~> Bett-Lightstrip    # annotates as an alternative
```

`->` is a plain replacement and keeps HA's local intent matching working.
`~>` keeps what was heard and adds the alternative as a hint (see
[Speaker Context](Speaker-Context#ambiguity-markers--inline-or-sidecar)).
Matching is case-insensitive on word boundaries, longer phrases win, `#`
starts a comment.

Rules always win over the automatic correction below — they run first.

## 3. Automatic name correction

The one that needs no rules and works with every backend. It maps spans of
the transcript onto names Home Assistant actually has:

```
"schalte das Bad-Lightstrip ein"  →  "schalte das Bett-Lightstrip ein"
```

### How it decides

1. **Candidates** come from the full mirrored vocabulary — uncapped, since
   a local index has no length budget — plus your own terms. Indexed by
   **Kölner Phonetik**, a German phonetic code. That matters: "Bad" and
   "Bett" both encode to `12`, which is *why* the engine confuses them, and
   pure edit distance ranks them far apart.
2. **Scoring** blends sequence similarity, character-trigram overlap and a
   bonus when the phonetic codes match exactly.
3. **Two ways in.** Either the score clears *Minimum similarity* (default
   0.82), or — when the phonetic codes are identical — a bar 0.10 lower,
   because sounding the same is strong evidence of a mishearing rather
   than a coincidence.
4. **The margin decides ties.** The winner must lead the runner-up by
   *Minimum lead* (default 0.10). If "Bett-Licht" and "Bad-Licht" are both
   almost equally close, picking one is a coin flip — so nothing is
   replaced. Same reasoning as the speaker [margin gate](Tuning#margin-gate).

Phonetics may *propose*, never decide: "Bad" and "Bett" sound identical,
and only the entity list knows which one you own.

### What it never touches

- text that already matches a known name — nothing to fix
- spans shorter than 4 characters
- common German words (there's a stop list), so "mach das Licht an" stays
  as it is
- anything an explicit dictionary rule already handled

### Why this is the right place for it

The result is **plain text**. Unlike an inline `[oder: …]` marker it
doesn't break HA's local intent matcher — it *helps* it, because
"Bad-Lightstrip" matches no entity while "Bett-Lightstrip" does. And
because it runs on Murdock's side after transcription, it is independent
of which STT engine you use.

### Recurring corrections become rules

Every applied correction is counted. Under **Recurring corrections** the
frequent ones appear with a *Make it a rule* button, which writes an exact
`->` entry into the dictionary and enables that tier.

Worth doing: an exact rule is faster, fully deterministic, and the fuzzy
matcher never has to decide it again. It is deliberately a click and not
an automatism.

### Tuning

Start with the defaults. If corrections you want aren't happening, lower
*Minimum similarity* in 0.02 steps and watch the recognition log. If
something gets replaced that shouldn't, raise *Minimum lead* first — that
targets ambiguity specifically, rather than making everything stricter.

## 4. Dual transcript

Two engines on the same audio, disagreements surfaced as alternatives.
Costs the latency of the slower engine — since 0.8.2 the recognition log
shows both engines' times so you can judge whether that's worth it. See
[Speaker Context](Speaker-Context#ambiguity-markers--inline-or-sidecar)
for where the markers end up.
