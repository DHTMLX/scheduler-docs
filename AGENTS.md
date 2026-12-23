# DHTMLX Scheduler Documentation

Documentation for the DHTMLX Scheduler library lives here.

Always read/write files as UTF-8 without BOM.

Translations live in the `i18n` folder. To sync the translations with English, or to translate a page, use the `sync-translations` skill (`.agents/skills/sync-translations/SKILL.md`). It runs the tool in `scripts/i18n/` (see its `README.md`) and gives the language work to subagents. Its working files are in `.i18n-work/`, which git ignores.

The skill follows the translation rules of the shared `docs-i18n` skill. Use it instead of `docs-i18n` in this repo. The tool also writes the `.sync` marker of `docs-i18n` next to `.sync.json`; do not delete it: without it, `docs-i18n` translates the whole locale again.

Each locale records in `i18n/<locale>/docusaurus-plugin-content-docs/current/.sync.json` which English version each translated page matches. After you bring a translated page up to date with the current English page by hand, run `node scripts/i18n/i18n.mjs sync mark --locale <locale> --page <page> --write` and commit the `.sync.json` change with the page. Do not run `sync mark` after other edits of a translated page: it would hide English changes that the page still lacks.
