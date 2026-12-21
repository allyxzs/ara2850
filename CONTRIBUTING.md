# Contributing to ARA 2850 — Historian · Navigations

Thank you for helping improve this local-first, trilingual (EN/PT/ES) history and heritage agent. Contributions of content, translations, tests and accessibility fixes are all welcome.

## Principles
- **Local-first:** the agent must keep working by opening `index.html` with no build step, no account and no server. Do not add trackers, analytics or network calls that send user notes anywhere.
- **Evidence first:** historical content must distinguish evidence, inference and speculation. Never invent a logbook entry, date, quotation or citation.
- **Trilingual parity:** every user-facing string, prompt and document exists in English, Portuguese (pt-BR) and Spanish. If you add or change one language, update the other two in the same pull request — or clearly mark the missing translation in the PR description so a translator can follow up.
- **Respectful history:** colonization, enslavement and dispossession are named plainly; affected communities are centered, not erased.

## Development
1. Clone the repository and open `index.html` in a browser. There is nothing to install.
2. Make your change in small, focused commits with clear messages.
3. Run the test suite before committing:

   ```bash
   node tests/run.mjs
   ```

   The tests check the page structure, the three language blocks, required files (`docs/banner.svg`, `docs/guide.md`, `examples/scenarios.md`) and the CI/Pages workflows. CI runs the same command on every push and pull request.
4. If you touch the interface, check it in EN, PT and ES, at a narrow mobile width and with keyboard navigation only.

## Content contributions
- New scenarios go in `examples/scenarios.md`: situation, prompt, what a good answer contains, and PT/ES summaries.
- Guide improvements go in `docs/guide.md`, keeping the three language sections in parity.
- Cite real sources for historical claims (archive, collection, publication). Link primary sources where possible.

## Pull requests
Describe what changed and why, note any translation gaps, and confirm `node tests/run.mjs` passes. Small PRs are reviewed faster than large ones. By contributing you agree your work is licensed under the repository's MIT license.

## Português (resumo)
Contribuições são bem-vindas. Mantenha o caráter local-first (sem build, sem conta, sem rastreadores), a paridade trilíngue EN/PT/ES em toda mudança e a distinção entre evidência, inferência e especulação. Rode `node tests/run.mjs` antes de enviar e descreva lacunas de tradução no PR.

## Español (resumen)
Las contribuciones son bienvenidas. Mantén el carácter local-first (sin build, sin cuenta, sin rastreadores), la paridad trilingüe EN/PT/ES en cada cambio y la distinción entre evidencia, inferencia y especulación. Ejecuta `node tests/run.mjs` antes de enviar y describe las lagunas de traducción en el PR.
