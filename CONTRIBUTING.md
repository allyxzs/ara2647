# Contributing to ARA 2647 — Earth Cartographer · Caves

Obrigado por contribuir! Thanks for contributing! ¡Gracias por contribuir!

## Principles
- **Local-first:** the agent page must work offline from `index.html`, with no account, tracking or required network calls. Notes stay on the device.
- **Trilingual parity (i18n):** every user-facing string exists in English, Portuguese (pt-BR) and Spanish. Update `README.md`, `README.pt-BR.md`, `README.es.md` and in-page strings together.
- **Responsible cartography:** state datum, survey grade and closure error; never publish exact coordinates of vulnerable caves or bat roosts.

## Development
1. Open `index.html` in a browser to try changes locally.
2. Run the checks before committing:

   ```sh
   node tests/run.mjs
   ```

3. CI runs the same command on push and pull request; Pages deploys the static site from `main`.

## Pull requests
- Keep commits focused; update `CHANGELOG.md` for user-visible changes.
- Do not add dependencies, build steps or external assets without discussion.
