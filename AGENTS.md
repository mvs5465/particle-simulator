# AGENTS.md

Instructions for human + AI contributors in this repository.

## Product

- `particle-simulator` is a small standalone browser particle sandbox.
- The entire app currently lives in `index.html`.
- Keep the project lightweight and easy to run locally.

## Working Rules

- Prefer direct edits to `index.html` over adding build tooling.
- Preserve the single-file nature unless there is a clear payoff.
- Keep controls and simulation behavior understandable without extra setup.
- Favor browser-based verification over heavy tooling.

## Verification

- Open `index.html` directly in a browser, or serve the directory with `python3 -m http.server 8080`.
- If you change simulation behavior, verify the canvas renders and the basic controls still work.
