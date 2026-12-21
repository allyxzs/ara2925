# Contributing to ARA 2925 · Host · Lighting

Thank you for helping improve this local-first, trilingual (EN/PT/ES) home agent. Contributions of code, translations, documentation and lighting scenes are welcome.

## Principles

- **Local-first:** features must work offline in the browser, with no account and no required network calls. User data stays on the device unless the user explicitly exports it.
- **Trilingual parity:** every user-facing string exists in English, Português (pt-BR) and Español. When you add or change a string, update all three languages in the same change; never leave one language behind.
- **Small and readable:** this is a single-page agent (`index.html`) plus docs and tests. Prefer clear, dependency-free code over frameworks.
- **Accessible light:** scenes and UI should respect contrast, reduced-motion preferences and people sensitive to flicker or glare.

## Running the tests

```sh
node tests/run.mjs
```

The test script checks the page structure, the three language blocks and the required files. It must pass before you open a pull request; CI runs the same command on every push and pull request.

## Making a change

1. Fork the repository and create a branch from `main`.
2. Make one focused change per commit, with a clear message such as `Add warm dinner scene` or `Fix Spanish label for hallway`.
3. If you touched user-facing text, verify EN/PT/ES parity and update `README.md`, `README.pt-BR.md` and `README.es.md` together when the change is described there.
4. Run `node tests/run.mjs` and open `index.html` locally to check the page in all three languages.
5. Open a pull request describing what changed, why, and how you tested it.

## Documentation

Usage guidance lives in `docs/guide.md` (trilingual) and worked examples in `examples/scenarios.md`. New scenarios should include the English version plus Portuguese and Spanish summaries, and should stay specific to the Host role and the Lighting theme.

## Reporting problems

Open an issue with your browser, language, the room/scene involved and the steps to reproduce. Please do not include personal data — remember, this agent is designed so that data never has to leave your home.
