# Checking or improving a translation

Thank you for helping churches see Projection Team in their own language.

1. Open `packs/<code>.json` for your language (for example `packs/ko.json`).
2. In `strings`, the left side is the English text and the right side is the translation. Change only the
   right side. To translate a text that is missing, add a line with the English text on the left exactly as it
   is in the template, `en.json` in the app's source.
3. Keep these exactly as they are:
   - Placeholders such as `{0}`, `{1}`, `{0:N0}` and named ones like `{countdown}`, `{clock}`, `{title}`.
     You may move them within the sentence.
   - `\n` (a new line) and `\t` followed by a keyboard shortcut, such as `\tCtrl+C`.
   - Spaces at the start or end of a text: it is joined to other text.
4. An underscore marks the menu's keyboard letter: `_File` means Alt+F. In languages written in Latin letters,
   put `_` before a letter of your word. In other scripts, add the English letter at the end, as in `파일(_F)`.
5. Song section names (Verse, Chorus, Bridge) stay in English where they are part of the lyrics format.
6. Send your changes as a pull request or an issue. When a pack changes, its `meta.version` goes up so computers
   that already have it download the new one.
