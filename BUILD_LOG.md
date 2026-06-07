# Build Log — Use a checklist.

> Append an entry whenever you change this site. Newest first.

## 2026-06-07 — Initial build

**Prompt:** /fairpoint — "use checklists. subject and name of subdomain"

**Problem:** Smart, experienced people skip steps on autopilot — and also waste effort
checklisting genuinely novel or trivial work. There was no Fairpoint quiz teaching *when*
a checklist actually earns its keep versus when it's just bureaucratic theater.

**Solution:** Scaffolded from `fairpoint-kit/template.html` (Playful Arcade design system)
with a site spec injected into `#site-config`. 40 scenarios across choices
`checklist` / `memory` / `skip`.

**Key decisions:**
- Subdomain: `usechecklists.fairpoint.website`
- Three-way choice set mirroring the example sites: `checklist` (the default/safe move),
  `memory` (trained "memory items" — correct only when stopping to read a list costs more
  than the error it prevents), and `skip` (genuinely novel/creative/trivial work that
  doesn't earn a list). Accent `--coral` on `memory` marks it as the tempting trap, even
  though it's correct in a narrow band of time-critical, drilled cases.
- Thesis built on the three-part test: a task earns a checklist only when it's
  *consequential, repeatable, AND error-prone* — miss any one and a list may be overkill.
- Bank biased toward `checklist` (~28), with ~6 `memory` and ~6 `skip` for the legit
  exceptions, so the pedagogical point lands without making the quiz one-note.

**Changed files:** `index.html`, `spec.json`, `CONTRIBUTING.md`, `BUILD_LOG.md`, `.gitignore`
