# `@qumra/cli` — commands & flow

The CLI is what scaffolds, runs, bundles, and publishes a theme. Themes are not deployed by `git push`; they're deployed by `qumra theme publish` (or one of the version-bumping aliases).

---

## Install

```bash
npm i -g @qumra/cli
# or per-project:
npm i -D @qumra/cli
```

---

## Commands

| Command | What it does |
|---|---|
| `qumra theme init` | Scaffold a new theme. Prompts for name; creates `widgets/`, `pages/`, `layouts/`, `templates/`, `settings/`, `locales/`, `assets/`, `ui/`, `docs/`, and `.qumra/qumra.config.json` (with `themeId`). |
| `qumra theme dev` | Local dev server with hot reload. Reads/writes `.qumra/file-hashes.json` to track what changed. |
| `qumra theme bundle` | Produce a versioned `.zip` (`<ThemeName>-vX.Y.Z.zip`) for distribution outside Qumra Cloud. |
| `qumra theme publish` | Push the current `.qumra/version` to Qumra Cloud as a new theme version. Updates `themeVersionId`. |
| `qumra theme patch` | Bump patch (`1.0.2` → `1.0.3`) and publish. |
| `qumra theme minor` | Bump minor (`1.0.x` → `1.1.0`) and publish. |
| `qumra theme major` | Bump major (`1.x.x` → `2.0.0`) and publish. |
| `qumra generate widget <name>` | Scaffold `widgets/<name>/{schema.json, widget.njk}` — alias: `qumra gen widget <name>`. |

---

## Typical flow

1. `qumra theme init`
2. `qumra theme dev` — leave running, edit files, page reloads.
3. Add widgets via `qumra generate widget <name>` then wire them into `pages/*.json`.
4. When ready: `qumra theme patch` (or `minor` / `major`) — publishes and bumps version in one shot.

---

## Files the CLI manages — **don't edit by hand**

- `.qumra/qumra.config.json` — `{ themeId, themeVersionId, version, themeName }`
- `.qumra/file-hashes.json` — change-tracking for incremental publish

Hand-editing breaks publish (Qumra Cloud rejects mismatched IDs).

---

## When NOT to run these for the user

`publish`, `patch`, `minor`, `major`, and `bundle` produce visible side-effects:

- `publish` / `patch` / `minor` / `major` push to Qumra Cloud (new version visible to merchants pulling this theme) and bump version.
- `bundle` writes a zip into the project root.

**Confirm before running.** `init` and `dev` are safer — `dev` just runs a local server; `init` creates files locally only (but ask before scaffolding into a non-empty directory).

---

## Documentation

Official docs: https://docs.qumra.cloud/docs/theme

Most themes also ship a `docs/` folder mirroring this content — read it when present, since it reflects the version of Qalab the theme targets.
