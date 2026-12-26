---
title: MDGlance
category: "online editor"
description: "MDGlance is a free Markdown reader and editor that runs in your browser."
icon: mdglance.png
website: https://mdglance.com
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
    available: p
    notes: "The reader shows each image's alt text. Markdown to Word includes images stored inside the file."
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
    notes: "Automatically generated. There's no way to set custom heading IDs."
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
    available: y
  - id: html
    available: p
    notes: "Safe HTML is allowed. Scripts, styles and forms are removed."
---

[MDGlance](https://mdglance.com) is a free Markdown reader and editor that runs in your browser. Open an .md file or paste Markdown to read it as a formatted page, with a table of contents, search, math, Mermaid diagrams and footnotes. Press Edit to change the text beside a live preview.

Files are read and rendered on your device and are not uploaded. MDGlance can save a document as a PDF, convert it to Word or HTML, and compare two versions. No account is needed.

{% include image.html file="/assets/images/tools/mdglance.png" alt="MDGlance Markdown reader" %}

MDGlance uses [remark](https://github.com/remarkjs/remark) and [rehype](https://github.com/rehypejs/rehype) with GitHub Flavored Markdown, so tables, task lists and strikethrough work as they do on GitHub.

{% include tool-syntax-table.html %}
