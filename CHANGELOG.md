# Changelog

## Unreleased

- **License:** changed from PolyForm Shield 1.0.0 to AGPL-3.0, with a commercial license available.

## 1.0.0

AnyFlow maps a user flow as real-size screens joined by arrows, kept in Git and reviewed on the AnyFeedback canvas.

- `anyflow` CLI: `init`, `add-screen` (`--file`, or `--url` frozen by AnySnap with a shared stylesheet), `add-variant`,
  `add-edge` (label, condition and the element the arrow leaves from), `check` and `open`.
- `flow` skill: how an agent builds the flow, proposes versions and handles comments on screens and arrows.
- Needs the AnyFeedback plugin 1.1.0 or newer.
