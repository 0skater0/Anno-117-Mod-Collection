# AGENTS.md

A collection of Anno 117: Pax Romana mods. Each mod is a folder of XML ModOps plus a `modinfo.json`, loaded by the Anno mod loader. Instructions for AI coding tools. [CONTRIBUTING.md](CONTRIBUTING.md) is the source of truth for everything not listed here.

## Layout

- One folder per mod in the repo root, named `[Category] Mod Name`.
- Inside: `modinfo.json`, `README.md`, `thumbnail.jpg`, `data/base/config/export/assets.xml` (the ModOps) and optionally `data/base/config/gui/texts_<language>.xml`.
- `GUIDs.md` lists every GUID in use. Existing mods are the template for a new one.

## Commands

There is no build, linter or automated test. Changes are tested in game: put the mod folder into `<user documents>/Anno 117/mods/`, start the game and check `mod-loader.log` for patch or dependency errors that mention the mod. If you cannot run the game, say so in the PR. Never claim a mod was tested in game when it was not.

## Code style

- XML: 4-space indentation. A short comment above each ModOp saying what it changes and, for a changed value, the default (`<!-- Base pipe capacity - default 75 -->`). Prefer a narrow `Path` or `GUID` over touching large parts of an asset.
- `modinfo.json`: 2-space indentation, `"Anno": 8`, an English `ModName` and `Description` at least, lowercase `ModID`.
- Texts: every visible string goes into `texts_english.xml`, keyed by its GUID in a `<LineId>` element. Other languages use the same GUID. Say in the PR if a translation is machine-made.
- Keep the mod's `README.md` in sync with what the mod does, including values someone could change by hand.

## Do not

- Use GUIDs outside `1742500000` to `1742599999`, and never take one from another author's range. If a change needs new GUIDs, ask in an issue first. Record every GUID you use in `GUIDs.md`.
- Change the major number of `Version` in `modinfo.json`. Fixes raise the patch number and features the minor number. Suggest the bump in the PR, the maintainer applies it. A version change also adds its `## <version>` section to the mod's `CHANGELOG.md`.
- Touch more than one mod in a PR, or rename a mod folder or `ModID`.

## Before opening a PR

One mod per PR, tested in game, and the PR says which game version you tested with and what you tried. Branch from `master`, keep the PR small, fill in the template. The description names the AI tool and what it did, see [AI-assisted contributions](CONTRIBUTING.md#ai-assisted-contributions). Write the description and review replies yourself.
