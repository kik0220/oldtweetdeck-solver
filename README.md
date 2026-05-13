# oldtweetdeck-solver

Self-hosted X-Client-Transaction-Id solver for a personal fork of
[OldTweetDeck](https://github.com/dimdenGD/OldTweetDeck).

Serves `docs/solver.html` via GitHub Pages. The OldTweetDeck extension
fork loads this page as an isolated-origin `<iframe>` to evaluate X's
obfuscated challenge JS and compute the transaction id.

## File

- `docs/solver.html` — verbatim mirror of the audited solver, served at
  `https://kik0220.github.io/oldtweetdeck-solver/solver.html`

## Audit

Audit metadata (SHA-256, update flow, verification procedure) lives in
the extension repository's `docs/audit/README.md`.

## License

The original `solver.html` source is taken from
[dimdenGD/OldTweetDeck](https://github.com/dimdenGD/OldTweetDeck) (MIT).
This repository preserves it byte-for-byte. MIT.
