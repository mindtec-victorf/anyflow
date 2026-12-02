---
name: flow
description: Use when the user wants to map, prototype or review a user flow as screens joined by arrows — "map the import flow", "show the screens of this flow", "flow with versions", "prototype the onboarding", "anyflow". Builds a flow folder in the repo (flow.json, one HTML file per screen and version, arrows with their condition) and opens it on the AnyFeedback canvas, where people comment on screens and arrows and choose versions while the agent edits the files.
---

# AnyFlow — a user flow as screens and arrows, kept in Git

Needs the AnyFeedback plugin 1.1.0 or newer (its canvas, comments and AnySnap freezing). Set the CLI once per session:

```bash
AF="python3 ${CLAUDE_PLUGIN_ROOT}/skills/flow/scripts/anyflow.py"
```

Every verb prints one JSON line; on failure, `{"error": "..."}` and exit status 1. If the error says AnyFeedback is missing, tell the user to install it and stop.

## 1. Build the flow

A flow is a folder, usually `flows/<name>/` in the project repo. Ids are lowercase letters, digits and hyphens.

```bash
$AF init --flow flows/import --title "Import participants"
$AF add-screen --flow flows/import --id list --label "Imports" --url http://localhost:8010/imports --before "http://localhost:8010/test/session"
$AF add-screen --flow flows/import --id new --label "New import" --file drafts/new.html
$AF add-edge --flow flows/import --from list --to new --label "Clicked New import" --logic "managers only" --selector "a[href$='/new']"
$AF check --flow flows/import
```

- **Screens of a running app:** `--url` freezes the page with AnySnap (personal data replaced, scripts removed). Screens of one flow share one stylesheet in `shared/`: fix the CSS there once and every screen follows. A state with no URL of its own (open menu, dialog): add `--click "<text or selector>"` and `--wait "<selector>"`.
- **Screens that do not exist yet:** write one self-contained HTML file and add it with `--file`. Start from a frozen screen of the same app and edit it, so the look matches.
- **Arrows:** `--selector` names the element of the source screen the arrow leaves from (the button or link the person uses); `--logic` is the condition, shown on hover.
- **Sizes:** `--width` and `--height` in px (defaults 1440 × 900).

## 2. Versions

To propose another version of a screen, copy its HTML, change it and add it as a variant:

```bash
$AF add-variant --flow flows/import --screen new --id new-upload --label "Upload first" --file flows/import/drafts/new-upload.html
```

The screen stays the chosen version. People choose on the canvas (the check on a version's label), which writes `chosen` into flow.json; to choose yourself, set `chosen` in flow.json.

## 3. Open it for comments

```bash
$AF open --flow flows/import --chat <your AnyFeedback chat id> --label import
```

Give the user the `url`. From here on, comments, questions and choices follow the AnyFeedback skill: arm its watcher, handle each comment, and edit the files in the flow folder; the canvas reloads a screen as soon as its file changes, so finish without `--publish`. A comment on an arrow says `edge=<from>→<to>`: change that arrow in flow.json or the screens it joins. To ask the people something about a screen or an arrow, use AnyFeedback's `ask`.

## Rules

- Run `check` after editing flow.json by hand.
- Never start the app's servers or change its code to draw a screen: freeze what runs, or write HTML.
- Never commit the flow folder unless the user asks; it is theirs to review in Git.
