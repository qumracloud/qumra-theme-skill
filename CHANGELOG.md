# Changelog

All notable changes to `qumra-theme-skill` are documented here. This file follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and the project uses [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.1.0] — 2026-05-05

### Added
- `references/ui-partials.md` — reusable `ui/*.njk` partial patterns and locals contracts.
- `references/debugging.md` — troubleshooting playbook for the 10 most common Qumra theme issues.
- `examples/widget-faq-accordion/` — second example covering repeatable blocks.
- Accessibility section in `SKILL.md` covering ARIA, semantic HTML, focus, contrast, keyboard support.
- `allowed-tools` declaration in `SKILL.md` frontmatter.

### Changed
- Tightened `description` in `SKILL.md` frontmatter from ~600 to ~400 characters for better trigger classification.
- Resolved `slug` vs `handle` inconsistency: `handle` is now canonical, `slug` documented as legacy alias.
- Updated "Files in this skill" and README layout tree to reflect new files.

## [1.0.0] — initial release

- `SKILL.md` with project detection, Qalab quick reference, hard rules, and task playbooks.
- `references/` covering qalab, widgets, pages, settings, store-ajax, cli.
- `examples/widget-banner/`, `examples/page-index.json`, `examples/layout.njk`.
- `assets/QUMRA-AI-CONTEXT.md` as a standalone MEMORY.md cheat sheet.
