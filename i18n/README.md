# Translation files

The Bahasa Indonesia edition of the chapters as plain text, for review. One file per chapter:

- `id/chNN.yml`: the translation. **Edit this one.**
- `en/chNN.yml`: the English it translates, generated, never edited. Entry `n` here is entry `n` there, so the two
  files can be opened side by side (or diffed) and read block by block.

A block is a markdown or raw cell of the chapter notebook (`n` is the cell's position). `comments` lists the alt texts of
the pictures and the code comments: English on the left, Indonesian on the right. Code and cell outputs are never
translated, so every command line is the tested one, and every number in an output is the measured one.

## Reviewing

1. Open `en/chNN.yml` and `id/chNN.yml` next to each other.
2. Change the Indonesian under `id:` (or the right-hand side of a comment). Keep the indentation of the block.
3. Keep `ledger Lnn` literal (the site turns it into a link), and keep code in backticks and file names as they are.
4. Rebuild the chapter and check the site:

```
python tools/i18n.py build NN
python tools/site.py render
```

Numbers in the Indonesian text use a decimal comma and a thousands dot (0,05; 4.455). Numbers in code and in outputs stay
as printed (0.05). Agreed terms and conventions: [glossary.md](glossary.md).

## Links

Links keep the file name and the `#anchor` of the **English** text. `build` finds the Indonesian heading at the same place
and writes its anchor, so you can change a heading without touching the links. `[=](#anchor)` takes the Indonesian
heading as its text, too. A link to a chapter that has no Indonesian version yet goes to the English page. After a new
translation, run `python tools/i18n.py build` without a number, and the links of all chapters are up to date.

## When the English changes

Each entry stores `en`, a short hash of the English block it translates. `python tools/i18n.py build NN` stops and
names the entries whose English has changed: compare them in `en/chNN.yml` (refreshed by
`python tools/i18n.py en NN`), retranslate, and copy the new hash from `en/chNN.yml` into `id/chNN.yml`. A comment
that no longer exists in the English code also stops the build.

`python tools/i18n.py check` builds every translated chapter in memory and reports whether it matches the files in `id/`.
