<h1 align="center">AnyFlow</h1>

<p align="center"><b>Map a user flow as real screens joined by arrows, keep it in Git, and review it with the agent on one canvas.</b></p>

<p align="center">
  <a href="https://github.com/mindtec-victorf/anyflow/actions/workflows/ci.yml"><img src="https://github.com/mindtec-victorf/anyflow/actions/workflows/ci.yml/badge.svg" alt="CI"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-AGPL--3.0-blue.svg" alt="License: AGPL-3.0"></a>
  <img src="https://img.shields.io/badge/Windows-supported-0078D6?logo=windows&logoColor=white" alt="Windows">
  <img src="https://img.shields.io/badge/Linux-supported-FCC624?logo=linux&logoColor=black" alt="Linux">
</p>

A flow is a folder in your repo: `flow.json` plus one HTML file per screen and per version. The agent builds it
(freezing screens of the running app with [AnySnap](https://github.com/mindtec-victorf/anysnap), or writing the
ones that do not exist yet) and opens it on the [AnyFeedback](https://github.com/mindtec-victorf/anyfeedback) canvas:

- **Screens like a Figma prototype:** real size, dragged anywhere, any width from phone to 1920 px.
- **Arrows from the element:** each arrow leaves the button or link the person uses; its label and condition show on hover.
- **Versions side by side:** pick one with a click, and `chosen` is written into flow.json; hide the others.
- **Comments where they belong:** on a screen, an area, an arrow, or as a question the agent pins for you. They reach
  the agent's chat, it edits the files, and the canvas updates live.
- **One stylesheet:** screens frozen from one app share their CSS, so a CSS fix is made once.

## Install

AnyFlow runs on the AnyFeedback plugin (1.1.0 or newer). In Claude Code:

```
/plugin marketplace add mindtec-victorf/anyfeedback
/plugin install anyfeedback@anyfeedback
/plugin marketplace add mindtec-victorf/anyflow
/plugin install anyflow@anyflow
```

Python 3.10+. Freezing running screens (`--url`) also needs Node.js 22.13+ and AnySnap.

## Use

Ask the agent: *"map the import flow"*. Or drive the CLI yourself:

```bash
AF="python3 skills/flow/scripts/anyflow.py"
$AF init --flow flows/import --title "Import participants"
$AF add-screen --flow flows/import --id list --label "Imports" --url http://localhost:8010/imports
$AF add-screen --flow flows/import --id new --label "New import" --file drafts/new.html
$AF add-edge --flow flows/import --from list --to new --label "Clicked New import" --logic "managers only" --selector "a.new"
$AF add-variant --flow flows/import --screen new --id new-upload --label "Upload first" --file drafts/new-upload.html
$AF check --flow flows/import
$AF open --flow flows/import --chat my-chat
```

Every verb answers with one JSON line. `open` prints the canvas URL.

## Learn more

- [skills/flow/SKILL.md](skills/flow/SKILL.md): how an agent builds and reviews a flow.
- [CHANGELOG.md](CHANGELOG.md): what is in each release.

## License

The code is licensed under the [AGPL-3.0](LICENSE): anyone may use, study, change and redistribute it.

Anyone who offers the software as a network service, changed or not, must publish the source code of their changes under the AGPL.

A commercial license is available for companies that cannot use the AGPL or want other terms. To ask for one, open an issue in this repository titled "Commercial license".
