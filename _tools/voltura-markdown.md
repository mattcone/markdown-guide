---
title: Voltura Markdown
category: documents
description: "Markdown reader and editor for Windows with a live preview."
icon: voltura-markdown.png
website: https://markdown.voltura.se/
syntax:
  - id: headings
    available: y
  - id: paragraphs
    available: y
  - id: line-breaks
    available: y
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
  - id: tables
    available: y
  - id: fenced-code-blocks
    available: y
  - id: syntax-highlighting
    available: y
    notes: "The preview colors code for recognized language labels. HTML export retains the language class without the preview colors."
  - id: footnotes
    available: p
    notes: "Simple footnotes work. Indented continuation paragraphs in a long footnote may appear outside the note."
  - id: heading-ids
    available: p
    notes: "Headings get automatic IDs. A custom ID such as `{#custom-id}` remains part of the heading text."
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
    notes: "Use the HTML `<sub>` tag instead."
  - id: superscript
    available: n
    notes: "Use the HTML `<sup>` tag instead."
  - id: auto-url-linking
    available: y
  - id: disabling-auto-url
    available: y
  - id: html
    available: p
    notes: "The native preview handles a subset of HTML, including formatting tags, tables and images."
---

[Voltura Markdown](https://markdown.voltura.se/) is a free, open-source Markdown reader and editor for Windows 10 and 11. It opens files in reading mode. Switch to the split view to edit the source alongside a live preview. The two panes scroll together.

You can navigate by heading, check off tasks in the preview, and export a document as HTML. The application is available as a portable executable or an installer.

{% include tool-syntax-table.html %}
