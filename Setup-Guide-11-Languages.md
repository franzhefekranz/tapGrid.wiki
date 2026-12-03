## 11. Languages

tapGrid can be fully translated: web interface, terminal (touch and LCD), exports and these guides. German and English are included. Further languages can be added without programming knowledge, also with an online translator.

### 11.1 Setting the language

| Where | Setting |
| --- | --- |
| Web interface | language selection at the bottom of every page or under **Password**; without a choice of your own the browser language, otherwise the default language |
| Default language | web interface → **Settings → Default language** |
| Terminal | follows the default language of the server; its own language with `sprache = en` in the `[terminal]` section of `config.ini` |
| Exports | in the language of the person exporting |

### 11.2 Where the texts are

All texts are stored as tables in the `i18n/` folder: one row per text, one column per language. The files are CSV (UTF-8, semicolon) and can be opened and saved directly with Excel or LibreOffice Calc.

| File | Content |
| --- | --- |
| `i18n/texte.csv` | web interface, terminal, LCD and exports; columns `schluessel`, `bereich`, `max`, `hinweis`, followed by one column per language |
| `i18n/anleitung_bedienung.csv` | user guide, one paragraph, list item or table row per row |
| `i18n/anleitung_einrichtung.csv` | setup guide |

Rules for translations:

- Text in curly braces such as `{name}` or `{n}` is a placeholder and stays unchanged; `\n` is a line break.
- Column `max`: at most this many characters (the LCD 1602 has 16 characters per line).
- Rows with the area `format` are date and number formats such as `%d.%m.%Y`: only adapt the order and separators.
- In the guides, Markdown characters are kept: `**bold**`, `` `code` `` and links `[text](address)`; only the text is translated.
- Empty cells show the German text.

### 11.3 New language with an online translator

Example French. On a PC with Python 3 and `openpyxl`, or directly on the server in the project folder:

1. Create the language: `python3 tools/sprachen.py neu fr "Français"`. This adds the column `fr` to all tables.
2. Export the texts to be translated: `python3 tools/sprachen.py export fr`. This creates `uebersetzung/fr.xlsx` (only column A with the German texts, without keys) and `uebersetzung/fr.zuordnung.json`.
3. Upload `fr.xlsx` to an online translator, e.g. DeepL (**Translate files**) or Google Translate (**Documents**), choose the target language and download the translated file. Do not re-sort or delete any rows.
4. Bring it back: `python3 tools/sprachen.py import fr uebersetzung/fr_uebersetzt.xlsx`. The tool writes the texts into the column `fr` and warns if a placeholder was changed.
5. Check: `python3 tools/sprachen.py pruefen --ausfuehrlich`. Correct the reported cells (broken placeholders, LCD texts that are too long) by hand in Excel.
6. In `texte.csv`, adapt the rows `format.*` for the language, e.g. `%d/%m/%Y` and `,` as decimal separator.
7. Generate the guides: `python3 tools/sprachen.py anleitungen`. This writes `docs/anleitung/fr/`.
8. Restart the web interface (`sudo systemctl restart tapgrid-web`): “Français” appears in the language selection. Also copy the new version to the terminals (8.2).

Commands in the code blocks of the guides are not translated by machine; they appear in the English version until someone fills in the cells by hand. Free online translators limit the file size; in that case export and import separately with `--teil texte`, `--teil bedienung` and `--teil einrichtung`. `python3 tools/sprachen.py liste` shows how complete each language is.

### 11.4 Without the tool: directly in Excel

1. Open `i18n/texte.csv` with Excel (a double-click is enough, special characters are kept).
2. Add a new column on the right and enter the language code in row 1, e.g. `fr`.
3. Select the `de` column, copy it, paste it into the text field of an online translator, copy the result and paste it into the new column from row 2. With very many rows, work in blocks.
4. Enter the name of the language in the row `sprache.name` (`Français`) and adapt the rows `format.*`.
5. Save as **CSV UTF-8 (comma delimited)**. tapGrid recognises semicolon and comma as separators.
6. Run `python3 tools/sprachen.py pruefen`.

The guide tables work the same way; afterwards run `python3 tools/sprachen.py anleitungen`.

### 11.5 Guides, images and PDFs

- The template is the German guides in `docs/anleitung/de/`. After changes there, run `python3 tools/sprachen.py anleitungen`: new or changed paragraphs appear in the tables with an empty translation, unchanged ones keep their translation.
- Images: if an image with the same name exists in `docs/anleitung/bilder/<language>/`, it is used instead of the German one. `python3 tools/screenshots.py fr` creates the screenshots of the web interface and the terminal images with test data in that language (needs Playwright and Chrome, see the top of the file).
- PDFs: `python3 tools/anleitungen_pdf.py` builds both guides for every language into `dist/anleitungen/`. On GitHub the workflow **Anleitungen als PDF** does this on every change under `docs/anleitung/` or `i18n/`.

### 11.6 Limits

- The LCD 1602 only knows Latin letters and German umlauts; accents are dropped (é → e), other scripts appear as “?”.
- The PDF export uses the DejaVu Sans font if it is installed (package `fonts-dejavu-core`, included in Raspberry Pi OS). This also covers Greek and Cyrillic; for Chinese, Japanese or Arabic the font is missing.
- Holidays and break rules follow German law, regardless of the language.
