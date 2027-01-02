---
title: Markdown Fold
category: "online editor"
description: "Markdown Fold opens local folders and ZIP files so you can check links between documents."
icon: markdown-fold.png
website: https://markdownfold.com/
syntax:
  - id: headings
    available: y
  - id: paragraphs
    available: y
  - id: line-breaks
    available: y
    notes: "End a line with two spaces or a backslash."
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
    notes: "Open the containing folder or ZIP to display local images. Remote images stay hidden until you select **Load images**."
  - id: tables
    available: y
  - id: fenced-code-blocks
    available: y
  - id: syntax-highlighting
    available: y
  - id: footnotes
    available: y
  - id: heading-ids
    available: p
    notes: "The viewer generates IDs from headings. A custom ID such as `{#intro}` appears as text in the heading."
  - id: definition-lists
    available: n
  - id: strikethrough
    available: y
  - id: task-lists
    available: y
    notes: "The preview shows checkboxes. HTML exports use plain text markers such as `[x]`."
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
    available: y
  - id: html
    available: p
    notes: "Inline formatting tags such as `<em>` and `<strong>` work. The preview filters HTML."
see-also:
  - name: How to open a Markdown ZIP with local images
    link: https://markdownfold.com/guides/open-markdown-zip
---

[Markdown Fold](https://markdownfold.com/) is a free Markdown viewer and editor that runs in your browser without an account. You can paste text, open a file, or open an entire folder or ZIP archive.

If you open a `README.md` file by itself, the browser can't read adjacent files. Open the project folder instead to see local images and follow links to other documents. For example, selecting `[Setup](docs/setup.md#install)` opens the Install heading in `docs/setup.md`. Choose **Check links** to find missing files and headings before sharing the archive.

The preview also renders Mermaid flowcharts and sequence diagrams. You can export a single document as HTML, PDF, Word, or PNG. To keep the Markdown files and their local images together, export a project ZIP.

{% include tool-syntax-table.html %}
