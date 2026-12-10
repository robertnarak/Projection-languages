# Projection Team language packs

Interface translations for Projection Team. The app offers a pack when Windows is set to that language, and
lists every pack under Options › General › Language. Packs download only when someone chooses them.

- `index.json`: the list the app reads (code, names, version, size, SHA-256, right-to-left).
- `packs/<code>.json`: one pack per language. `strings` maps the English text to the translation.

A text missing from a pack shows in English, so a pack can be partly translated and still work.

All packs are currently **drafts**: machine-translated first versions that still need checking by a speaker of
the language. See [TRANSLATING.md](TRANSLATING.md) to help.
