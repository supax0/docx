<div align="center">

<img src="https://raw.githubusercontent.com/sultan-language/sultanc-vscode/main/icons/sultanc-logo.svg" alt="SultanC" width="80">

# docx

**Read and write Word documents**

<img src="https://img.shields.io/badge/license-MIT-blue" alt="MIT">

[العربية](../../README.md) · **English**

</div>

Reading and writing .docx files (ECMA-376): paragraphs, styles, lists, tables, pictures and sections, with right-to-left text.

## Features

- Right-to-left paragraphs and tables, with the fonts and sizes of complex scripts
- Styles of paragraphs, text and tables; numbered and bulleted lists of nine levels
- Nested tables and merged cells
- Pictures, links, bookmarks and fields
- Sections with page size, margins, columns, headers and footers
- The plain text of a whole document

## Installation

With [Supax](https://github.com/sultan-language/supax), in the project's directory:

```sh
supax add docx
```

## Modules

| Module | Arabic name | Contents |
|---|---|---|
| `docx.document` | `مستندات_وورد.مستند` | The document, its pictures and properties |
| `docx.paragraph` | `مستندات_وورد.فقرة` | Paragraphs, links and fields |
| `docx.run` | `مستندات_وورد.مقطع_نص` | Runs of text and how they look |
| `docx.table` | `مستندات_وورد.جدول` | Tables, rows and cells |
| `docx.styles` | `مستندات_وورد.أنماط` | Named styles |
| `docx.numbering` | `مستندات_وورد.ترقيم` | Lists |
| `docx.section` | `مستندات_وورد.قسم` | Sections and pages |
| `docx.reader.document` | `مستندات_وورد.قارئ.مستند` | Reading |
| `docx.writer.document` | `مستندات_وورد.كاتب.مستند` | Writing |
| `docx.error` | `مستندات_وورد.أخطاء` | Errors |

## Notes

- Tracked changes are read as if they were accepted.
- Footnotes, comments, equations and text boxes are neither read nor written: they are lost when a file is read and written again.
- Floating pictures are read as pictures in the line of text.

## License

[MIT](../../LICENSE)
