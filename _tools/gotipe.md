---
title: GoTipe
category: "editor component"
description: "GoTipe is a Markdown editor component for web applications."
icon: gotipe.png
website: https://gotipe.com/
notes: "Tested in the React PageEditor 0.1.6 with Markdown codec 0.1.3, the standard theme, and no optional syntax highlighter."
syntax:
  - id: headings
    available: y
    notes: "Both ATX (hash) and Setext (underlined) headings render."
  - id: paragraphs
    available: y
  - id: line-breaks
    available: y
    notes: "Two trailing spaces or a backslash start a new line. A soft line break becomes a space."
  - id: bold
    available: y
  - id: italic
    available: y
  - id: blockquotes
    available: p
    notes: "A single paragraph renders as a quote. Nested and multi-paragraph quotes display as read-only Markdown."
  - id: ordered-lists
    available: y
  - id: unordered-lists
    available: y
  - id: code
    available: y
  - id: horizontal-rules
    available: y
  - id: links
    available: p
    notes: "Inline links and angle-bracket autolinks work. A reference-style link with a separate definition stays as source text."
  - id: images
    available: p
    notes: "An image on its own line renders and keeps its alt text. An image in the middle of a paragraph stays as Markdown."
  - id: tables
    available: y
  - id: fenced-code-blocks
    available: y
  - id: syntax-highlighting
    available: n
    notes: "The default editor keeps the fence language. Rendering colored tokens requires the host to supply a highlighter."
  - id: footnotes
    available: n
    notes: "The reference and definition remain in the file. The editor does not connect them."
  - id: heading-ids
    available: n
    notes: "An explicit `{#custom-id}` displays as heading text."
  - id: definition-lists
    available: n
  - id: strikethrough
    available: y
  - id: task-lists
    available: y
    notes: "Clicking the checkbox updates its Markdown marker."
  - id: emoji-cp
    available: y
  - id: emoji-sc
    available: n
    notes: "The shortcode `:joy:` stays as text."
  - id: highlight
    available: n
  - id: subscript
    available: n
    notes: "In `H~2~O` the 2 renders with strikethrough."
  - id: superscript
    available: n
  - id: auto-url-linking
    available: y
  - id: disabling-auto-url
    available: y
    notes: "Putting a bare URL inside backticks keeps it as inline code."
  - id: html
    available: p
    notes: "Inline emphasis and strong tags render. A `details` block is displayed as read-only source."
---

[GoTipe](https://gotipe.com/) is an editor that developers can embed in a web application. Its [React page editor](https://gotipe.com/docs/ui/page-editor/) opens a Markdown string and gives the application the updated file after an edit. The application decides where to save it. We tested PageEditor 0.1.6 with Markdown codec 0.1.3 and the standard theme, without an optional code highlighter.

Some Markdown can survive a save even when the editor cannot render it. For example, a footnote definition remains in the file, but clicking the reference does not take the reader to the note. The table describes what readers see in the editor. The Markdown codec and headless packages use the MIT license. The editor UI tested here (0.1.6) had separate terms. The editor UI and themes have used the [MIT license since 0.1.7](https://github.com/veniameen/gotipe/blob/v0.1.9/docs-site/resources/licensing.md#check-an-existing-installation).

{% include tool-syntax-table.html %}
