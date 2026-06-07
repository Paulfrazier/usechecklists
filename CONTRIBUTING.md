# Contributing a scenario to Use a checklist.

Thanks for helping sharpen this quiz. Scenarios live in one place and the bar is low.

## TL;DR

1. Fork on GitHub and open `index.html`.
2. Find the `#site-config` JSON block near the top (`<script type="application/json" id="site-config">`).
3. Inside `"scenarios": [ … ]`, copy the template below and fill it in.
4. Open a PR. Keep it to one or a few scenarios.

## Scenario template

```json
{
  "q": "What someone is about to do, in one sentence.",
  "correct": "checklist",
  "why": {
    "checklist": "Why a checklist is the right call (or why it's wrong here).",
    "memory": "Why trained memory is the right call (or the failure mode if it isn't).",
    "skip": "Why no list is needed (or the failure mode if one is)."
  }
}
```

Where each `why` entry is what you'd say if the reader picked that choice.

## The choices for this site

- `checklist` — Use a checklist
- `memory` — From memory — you've drilled it
- `skip` — Skip it — no list needed

`correct` must be exactly one of those keys, and `why` must have an entry for **every**
key (no more, no fewer). The site validates this — a mismatched scenario won't render.

## Style

- Bias the bank toward the pedagogical point — most answers should be **checklist**.
- Keep `q` to one sentence. Quote-style ("you reply: …") works well.
- Keep each `why` punchy — one sentence, and **name the failure mode** for wrong answers.
- The quiz shuffles every session, so order doesn't matter.
- Copy is opinionated and concrete. No hedging, no filler.

More from [Fairpoint](https://fairpoint.website).
