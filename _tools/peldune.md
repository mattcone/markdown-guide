---
title: PELDUNE
category: documents
description: "PELDUNE is a Markdown editor for Windows and macOS that edits your .md files in place and lets you review outside changes before you save."
icon: peldune.png
website: https://www.peldune.com
syntax:
  - id: headings
    available: y
  - id: paragraphs
    available: y
  - id: line-breaks
    available: p
    notes: "A single newline is treated as a space, following CommonMark."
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
  - id: images
    available: y
    notes: "Remote images are not loaded automatically, for privacy."
  - id: tables
    available: y
  - id: fenced-code-blocks
    available: y
  - id: syntax-highlighting
    available: n
  - id: footnotes
    available: n
  - id: heading-ids
    available: n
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
    available: n
  - id: subscript
    available: n
  - id: superscript
    available: n
  - id: auto-url-linking
    available: y
  - id: disabling-auto-url
    available: n
  - id: html
    available: p
    notes: "HTML blocks are preserved and shown as blocks; inline HTML is shown as source and never executed."
see-also:
  - name: PELDUNE website
    link: https://www.peldune.com/
  - name: PELDUNE downloads
    link: https://www.peldune.com/download/
---

[PELDUNE](https://www.peldune.com) is a Markdown editor for Windows and macOS (Apple Silicon) that works on your `.md` files where they are.

When another program changes the file you have open — a coding agent such as Claude Code or Codex, a sync tool, or another editor — PELDUNE shows the incoming changes and lets you take or drop them before you save. Saving rewrites only the lines you edited and keeps the file's encoding and line endings, so git diffs stay small.

PELDUNE edits headings, lists and tables as they will look, with the raw Markdown one click away. Block Pick copies just the parts you need or turns them into a new document, Note Mode keeps a note beside your work, tables import and export CSV, Mermaid diagrams preview live, and documents export to PDF, HTML and DOCX. The application is paid software (USD 29.99 one-time for personal use) with a 14-day free trial; a Business license is USD 49.99 per seat.

{% include tool-syntax-table.html %}
