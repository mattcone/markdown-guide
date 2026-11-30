---
title: Lydie
category: "notes"
description: "Lydie is an open-source writing app that works on a folder of plain Markdown files."
icon: lydie.png
website: https://lydie.co
syntax:
  - id: headings
    available: y
  - id: paragraphs
    available: y
  - id: line-breaks
    available: y
    notes: "End a line with a backslash (`\\`) or two spaces. Lydie writes new line breaks with a backslash."
  - id: bold
    available: y
  - id: italic
    available: y
  - id: blockquotes
    available: y
  - id: ordered-lists
    available: y
  - id: unordered-lists
    available: y
  - id: code
    available: y
  - id: horizontal-rules
    available: y
  - id: links
    available: y
    notes: "You can link to other notes with the `[[note name]]` syntax."
  - id: images
    available: y
  - id: tables
    available: y
  - id: fenced-code-blocks
    available: y
  - id: syntax-highlighting
    available: y
    notes: "Uses [highlight.js](https://highlightjs.org/)'s common languages."
  - id: footnotes
    available: y
  - id: heading-ids
    available: n
    notes: "You can link to a heading with `[[note name#Heading]]`."
  - id: definition-lists
    available: n
  - id: strikethrough
    available: y
  - id: task-lists
    available: y
  - id: emoji-cp
    available: y
  - id: emoji-sc
    available: n
  - id: highlight
    available: y
  - id: subscript
    available: n
  - id: superscript
    available: n
  - id: auto-url-linking
    available: y
  - id: disabling-auto-url
    available: y
  - id: html
    available: p
    notes: "HTML is kept in the file unchanged, but the editor shows it as editable source instead of rendering it."
---

[Lydie](https://lydie.co) is an open-source writing app that works on a folder of plain Markdown files. It runs [in the browser](https://app.lydie.co) and as a [Mac app](https://github.com/lydiehq/lydie/releases). Your notes stay as ordinary `.md` files on your own disk, so you can open an existing Obsidian vault in place and keep using other editors on the same files.

{% include image.html file="/assets/images/tools/lydie.png" alt="Lydie Markdown application" %}

Lydie's editor works with blocks, like Notion: there's a `/` menu for inserting elements, and blocks can be rearranged with drag and drop. Pages link to each other with `[[wiki links]]` and show their backlinks. Databases are shown as tables, boards and calendars and stored as Obsidian Bases-compatible `.base` files. Beyond the syntax in the table below, Lydie also reads Obsidian-style callouts, `%%comments%%`, and math with `$` and `$$`. Markdown it has no editor element for, such as reference-style links, is kept in the file exactly as written.

Lydie is open source under the AGPL-3.0 license. An optional hosted service adds sync and real-time collaboration.

{% include tool-syntax-table.html %}
