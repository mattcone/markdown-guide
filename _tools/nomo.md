---
title: Nomo
category: documents
description: "Nomo is a free, open-source Markdown editor with Typora-style editing."
icon: nomo.png
website: https://nomo-md.pages.dev/en/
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
  - id: footnotes
    available: y
  - id: heading-ids
    available: p
    notes: "Nomo generates anchors from headings. A custom ID such as `{#custom-id}` stays in the heading text."
  - id: definition-lists
    available: n
  - id: strikethrough
    available: y
    notes: "Use two tildes on each side, as in `~~deleted~~`."
  - id: task-lists
    available: y
  - id: emoji-cp
    available: y
  - id: emoji-sc
    available: n
    notes: "Shortcodes such as `:joy:` remain plain text."
  - id: highlight
    available: p
    notes: "The editor recognizes `==highlighted text==`. Use `<mark>highlighted text</mark>` to keep the highlighting in HTML and Word exports."
  - id: subscript
    available: y
  - id: superscript
    available: y
  - id: auto-url-linking
    available: n
    notes: "Enclose the URL in angle brackets, as in `<https://example.com>`, to make it a link."
  - id: disabling-auto-url
    available: n
  - id: html
    available: p
    notes: "Nomo supports a subset of HTML, including `<mark>`, `<sub>`, and `<u>`."
see-also:
  - name: Nomo handbook
    link: https://nomo-md.pages.dev/en/guide/
  - name: Nomo GitHub repository
    link: https://github.com/nomo-md/nomo
---

[Nomo](https://nomo-md.pages.dev/en/) is a free, open-source Markdown editor for Windows, macOS and Linux. Like [Typora](/tools/typora/), it lets you write directly in the formatted document. Nomo’s developers rewrote its Markdown layout and rendering engine in Rust and built the desktop interface with GPUI.

In split view, you can edit the formatted document and the Markdown source side by side. For example, checking a task changes `- [ ]` to `- [x]` in the source. Switch back to the formatted document and choose Undo to clear the checkbox. All three views share the same undo history.

{% include tool-syntax-table.html %}
