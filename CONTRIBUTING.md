# Contributing to ARA 3005 — Dreamer · Dragons

Thank you for helping the Dreamer grow. This repository is a local-first, trilingual (EN/PT/ES) dreams-and-fantasy agent themed around dragons. Small, focused contributions are welcome: a new dream motif, a kinder prompt, a translation fix, an accessibility improvement.

## Ground rules
- **Local-first, always.** The core page (`index.html`) must keep working as a single static file, opened directly in a browser, with no account, no tracking and no network dependency. Do not add analytics, remote fonts or third-party scripts.
- **i18n parity is non-negotiable.** Every user-facing string, prompt and motif must exist in English, Portuguese (pt-BR) and Spanish with the same meaning and tone. A change in one language without the other two is incomplete.
- **Creative, not clinical.** The Dreamer supports journaling and imagination. Contributions must not add diagnosis, therapy, medical advice or fortune-telling claims.
- **Privacy by default.** Never commit real dream journals, names or personal data — use invented examples like the ones in `examples/scenarios.md`.

## Development
1. Clone the repository and open `index.html` in a modern browser. There is no build step.
2. Make your change, keeping the three locales in sync.
3. Run the test suite from the repository root:

   ```sh
   node tests/run.mjs
   ```

   The tests check repository structure and EN/PT/ES parity. They must pass before you open a pull request; CI runs the same command on every push and pull request.
4. If you add a file, check whether `tests/run.mjs` should know about it, and update `docs/guide.md` / `examples/scenarios.md` when behavior changes.

## Style
- Plain HTML/CSS/JS, no frameworks, no build tooling.
- Dragon imagery should stay evocative but readable: check contrast, keyboard focus and screen-reader labels in all three languages.
- Commit messages in the imperative, e.g. `Add storm-rider motif`, `Fix ES label parity`.

## Pull requests
Describe what changed, why, and how you verified it (including the `node tests/run.mjs` output). Mention explicitly that EN/PT/ES parity was checked. One topic per pull request keeps review fast.

## Português (resumo)
Contribuições são bem-vindas mantendo três regras: local-first (página estática única, sem conta nem rastreamento), paridade i18n completa entre EN/PT/ES e tom criativo, nunca clínico. Antes do pull request, rode `node tests/run.mjs` na raiz e confirme que os testes passam.

## Español (resumen)
Las contribuciones son bienvenidas manteniendo tres reglas: local-first (página estática única, sin cuenta ni rastreo), paridad i18n completa entre EN/PT/ES y tono creativo, nunca clínico. Antes del pull request, ejecuta `node tests/run.mjs` desde la raíz y confirma que las pruebas pasan.
