# Contributing to ARA 3085 · Dreamer · Prophecies

Thanks for helping the Dreamer grow. This is a local-first, trilingual (EN/PT/ES) dreams & fantasy agent: a single `index.html`, docs, examples and Node tests. No build step, no account, no server.

## Ground rules
- **Local-first:** never add trackers, analytics, accounts or required network calls. The page must work offline after first load and by opening `index.html` directly.
- **i18n parity:** every user-facing string exists in English, Portuguese (PT-BR) and Spanish with the same meaning and tone. A change in one language updates all three READMEs and the guide in the same pull request.
- **Prophecies are reflective, not predictive:** dream threads are questions and story material, never medical, financial or fate claims. Keep language gentle and non-deterministic.
- **Privacy:** dream entries belong to the dreamer. Do not add sharing, sync or export that sends data anywhere by default.

## Development
1. Clone the repository and open `index.html` in a browser.
2. Edit, then run the test suite:

   ```bash
   node tests/run.mjs
   ```

   Node 20+ is required; CI (`.github/workflows/ci.yml`) runs exactly this command on push and pull request.
3. Check all three languages (EN/PT/ES) in the page, `README.md`, `README.pt-BR.md`, `README.es.md` and `docs/guide.md`.
4. Keep commits small and specific: one concern per commit, imperative subject (for example `Add motif ledger example`).

## What to contribute
- New dream motifs, symbol readings and prophecy-thread prompts for the Dreamer, in all three languages.
- Usage scenarios in `examples/scenarios.md` (English in full, PT/ES summaries).
- Accessibility fixes: keyboard flow, contrast, reduced motion, screen-reader labels.
- Test coverage in `tests/run.mjs` for i18n parity and local-first guarantees.

## Pull requests
- Describe what changed, why, and how you tested it (`node tests/run.mjs` output).
- Mention any string you could not translate; a maintainer will help rather than merging a parity gap.
- Do not commit secrets, personal dream journals or generated artefacts listed in `.gitignore`.

## Português (resumo)
Contribua mantendo o desenho local-first (sem rastreadores, contas ou rede obrigatória), a paridade de i18n EN/PT/ES em toda string visível e o tom reflexivo das profecias de sonho. Rode `node tests/run.mjs` (Node 20+) antes do pull request e faça commits pequenos e específicos.

## Español (resumen)
Contribuye manteniendo el diseño local-first (sin rastreadores, cuentas ni red obligatoria), la paridad i18n EN/PT/ES en todo texto visible y el tono reflexivo de las profecías de sueño. Ejecuta `node tests/run.mjs` (Node 20+) antes del pull request y haz commits pequeños y específicos.
