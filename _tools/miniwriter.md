---
title: MiniWriter
category: documents
description: "MiniWriter is a Mac app for taking notes and writing drafts in Markdown."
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

[MiniWriter](https://miniwriter.app/) is a Markdown editor for Macs with Apple silicon. It’s handy if you use your text editor as a scratchpad. You can open a tab, jot something down, and close it without ever naming the file. MiniWriter saves each new note as a `.md` file in `~/Documents/MiniWriter/`.

To see how a Markdown table or task list will look, click the eye in the lower-right corner of the window or press **Command-R**.

{% include image.html file="/assets/images/tools/miniwriter-preview.png" alt="MiniWriter Preview showing a New York weekend checklist and itinerary table" %}

You don’t have to remember what you called a note to find it again. For example, to find the itinerary shown above, press **Command-P** and type `Chelsea`. MiniWriter searches both open and closed notes. Select the result to jump to the row for Sunday.

If you use Vim, you can enable the key bindings by selecting **View** > **Vim Mode**.

{% include tool-syntax-table.html %}
