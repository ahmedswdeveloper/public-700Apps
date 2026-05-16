# 700Apps Document Template Specification

> This document defines the structure, layout, and styling rules for all Word documents
> produced using the 700Apps template. It is used as a reference by Claude when generating `.docx` files.

---

## Page Layout

| Property        | Value                        |
|-----------------|------------------------------|
| Paper Size      | US Letter                    |
| Width           | 12240 DXA (8.5 inches)       |
| Height          | 15840 DXA (11 inches)        |
| Margin (all sides) | 720 DXA (0.5 inches)      |
| Layout          | `titlePg` (first-page-different header/footer) |

---

## Header

- **First page header**: Contains the **organization (client) logo**, centered or aligned per brand.
- **Default header** (all other pages): Same organization logo.
- No page numbers in header.

---

## Footer

- **First page footer**: Contains the **700Apps branding logo**, right-aligned.
- **Default footer** (all other pages): Same 700Apps branding logo, right-aligned.
- Two-column footer layout is done using **tab stops**, not tables.

---

## Typography

| Element     | Font    | Size  | Style          |
|-------------|---------|-------|----------------|
| Body text   | Arial   | 12pt (24 half-points) | Regular |
| Heading 1   | Arial   | 16pt (32 half-points) | Bold |
| Heading 2   | Arial   | 14pt (28 half-points) | Bold |
| Heading 3   | Arial   | 12pt (24 half-points) | Bold |

- Default text color: Black (`000000`)
- Headings color: Black (`000000`) — do NOT use blue or colored headings
- RTL support: Arabic content uses right-to-left (`bidi`) paragraph direction

---

## Spacing

| Element         | Before  | After   |
|-----------------|---------|---------|
| Heading 1       | 240 twips | 240 twips |
| Heading 2       | 180 twips | 180 twips |
| Body paragraph  | 0       | 160 twips |

---

## Tables

- Width: `9360 DXA` (full content width with 0.5" margins)
- Always use `WidthType.DXA` — never percentage (breaks in Google Docs)
- Always set both `columnWidths` on the table AND `width` on each cell
- Header row shading: `D5E8F0` with `ShadingType.CLEAR`
- Cell padding: `top: 80, bottom: 80, left: 120, right: 120`
- Border color: `CCCCCC` (light gray), `BorderStyle.SINGLE`, size 1

---

## Lists

- Use `LevelFormat.BULLET` with numbering config — never unicode bullet characters (•)
- Indent: `left: 720, hanging: 360`
- Numbered lists use `LevelFormat.DECIMAL`

---

## Images

- Format: PNG preferred
- Size specified in EMUs (914400 EMU = 1 inch)
- Always include `type` property in `ImageRun`

---

## Bilingual / Arabic Support

- Arabic paragraphs: set `bidirectional: true` on paragraph
- Arabic font: use same Arial (supports Arabic) or specify `"Arial"` with RTL direction
- Document may mix Arabic (RTL) and English (LTR) content

---

## Critical Rules (docx-js)

- Always set page size explicitly — docx-js defaults to A4
- Never use `\n` inside text — use separate `Paragraph` elements
- Never use unicode bullets — use `LevelFormat.BULLET` with numbering config
- `PageBreak` must be inside a `Paragraph`
- `ImageRun` always requires a `type` field
- Use `ShadingType.CLEAR` for table shading — never `SOLID`
- Never use tables as horizontal dividers — use paragraph bottom border instead
- For two-column footers, use tab stops — not tables

---

## Exception Handling (PL/SQL Logger)

When generating PL/SQL code related to document operations, use:

```sql
SA.HRSD_LOGGER.CREATE_LOG_RECORD('LOG_SOURCE', '', '', '', SQLERRM, SQLCODE, NULL);
```

Replace `LOG_SOURCE` with the actual procedure or function name.
