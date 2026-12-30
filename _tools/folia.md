---
title: Folia for Mac
category: "notes"
description: "Folia lets you edit Markdown notes as they render."
icon: generic.png
website: https://www.foliapad.com/
syntax:
  - id: headings
    available: y
    notes: "If you underline a heading with `=` or `-`, the underline remains visible."
  - id: paragraphs
    available: y
  - id: line-breaks
    available: y
    notes: "Press Return once. You don't need two trailing spaces. A trailing backslash remains visible."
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
    available: p
    notes: "Images in the note's folder appear in the editor and PDF. For an HTTPS image, the editor offers **Load Image**, but the PDF shows the caption instead."
  - id: tables
    available: y
  - id: fenced-code-blocks
    available: y
  - id: syntax-highlighting
    available: y
  - id: footnotes
    available: p
    notes: "Keep the definition on one line. Indented paragraphs after a blank line appear as a code block."
  - id: heading-ids
    available: p
    notes: "Use `[Flowers](#cut-flowers)` to link to `# Cut Flowers`. A custom ID like `{#daisy}` appears as part of the heading."
  - id: definition-lists
    available: n
  - id: strikethrough
    available: y
    notes: "Use two tildes on each side of the text."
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
    notes: "You can use the `<sub>` HTML tag instead."
  - id: superscript
    available: n
    notes: "You can use the `<sup>` HTML tag instead."
  - id: auto-url-linking
    available: y
  - id: disabling-auto-url
    available: y
  - id: html
    available: p
    notes: "Folia renders a subset of HTML, including `<em>`, `<strong>`, and `<u>`."
---

[Folia for Mac](https://www.foliapad.com/) is a note-taking application for Apple silicon Macs running macOS 14 or later. It opens Markdown files in your existing folders and lets you edit the formatted text directly. For example, you can drag a table row to a new position and Folia updates the Markdown in the file.

You can keep a note above other windows with Option-Command-P or choose **File > Export as PDF** to share a formatted copy.

Folia requires a one-time purchase to continue editing after the three-day trial. You can still read and export your notes without a license.

{% include tool-syntax-table.html %}
