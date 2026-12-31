---
title: MiniWriter
category: documents
description: "MiniWriter is a Markdown editor for Mac with local files and optional Vim commands."
icon: miniwriter.png
website: https://miniwriter.app/
syntax:
  - id: headings
    available: y
  - id: paragraphs
    available: y
  - id: line-breaks
    available: y
    notes: "Use two trailing spaces or a trailing backslash for a hard break."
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
    notes: "Preview renders local and HTTPS images."
  - id: tables
    available: y
  - id: fenced-code-blocks
    available: y
  - id: syntax-highlighting
    available: y
    notes: "Preview highlights code fences tagged with supported languages, including JSON and Python."
  - id: footnotes
    available: y
  - id: heading-ids
    available: p
    notes: "Preview generates heading anchors. For a custom target, append `[label]` to the heading and link with `[link text][label]`. The `{#custom-id}` form displays as text."
  - id: definition-lists
    available: y
  - id: strikethrough
    available: y
  - id: task-lists
    available: y
  - id: emoji-cp
    available: y
  - id: emoji-sc
    available: n
    notes: "Shortcodes such as `:joy:` display as text."
  - id: highlight
    available: y
    notes: "Use `==text==`."
  - id: subscript
    available: y
  - id: superscript
    available: y
  - id: auto-url-linking
    available: y
  - id: disabling-auto-url
    available: y
    notes: "Wrap a URL in backticks to display it as inline code."
  - id: html
    available: p
    notes: "Preview renders `<em>`, `<strong>`, `<br>`, and simple `<div>` blocks. A `<details>` block displays as text."
---

[MiniWriter](https://miniwriter.app/) is a Mac Markdown editor that saves notes as local `.md` files and opens them in tabs. Select **Preview** to see the formatted note, including tables and task lists. You can also enable Vim keybindings.

Search includes closed notes. If you saved the itinerary below and remember only the neighborhood, press ⌘P and search for `Chelsea`. Choose the result to reopen the note at the matching line.

{% include image.html file="/assets/images/tools/miniwriter-preview.png" alt="MiniWriter Preview showing a New York weekend checklist and itinerary table" %}

MiniWriter requires a Mac with Apple silicon and macOS 15 or later. The free seven-day trial starts when you register your first Mac. A one-time purchase of US$19.99 plus applicable taxes covers MiniWriter 1.x on up to three registered Macs at a time.

The support table reflects Preview in MiniWriter 1.0.1.

{% include tool-syntax-table.html %}
