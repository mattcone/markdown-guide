---
title: PC Tools Online Markdown Editor
category: "online editor"
description: "A free, browser-based Markdown editor with live preview. No account, and nothing you type is sent to a server."
icon: pc-tools-online.svg
website: https://pctoolsonline.com/tools/markdown-editor.html
syntax:
  - id: headings
    available: y
  - id: paragraphs
    available: y
  - id: line-breaks
    available: y
    notes: "Two trailing spaces or a trailing backslash. A single newline does not break the line."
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
    notes: "Images load from a URL. Nothing is uploaded or embedded."
  - id: tables
    available: y
    notes: "GitHub-flavored tables."
  - id: fenced-code-blocks
    available: y
  - id: syntax-highlighting
    available: n
    notes: "Code blocks are rendered as plain preformatted text."
  - id: footnotes
    available: n
  - id: heading-ids
    available: n
    notes: "Heading IDs are not generated, and custom IDs are not supported."
  - id: definition-lists
    available: n
  - id: strikethrough
    available: y
    notes: "Double tildes (`~~text~~`)."
  - id: task-lists
    available: y
    notes: "Rendered as read-only checkboxes in the preview."
  - id: emoji-cp
    available: y
  - id: emoji-sc
    available: n
  - id: highlight
    available: n
  - id: subscript
    available: n
    notes: "A single-tilde pair renders as strikethrough, not subscript."
  - id: superscript
    available: n
  - id: auto-url-linking
    available: y
  - id: disabling-auto-url
    available: y
    notes: "Wrap the URL in backticks."
  - id: html
    available: y
    notes: "Raw HTML is passed through to the preview without sanitizing, so only paste Markdown you trust."
---

The [PC Tools Online Markdown Editor](https://pctoolsonline.com/tools/markdown-editor.html) is a single-page, browser-based Markdown editor. You type Markdown on the left and a preview updates on the right as you type.

It is meant for quick drafts such as a README, a blog post or meeting notes. Parsing runs in your browser using the open source [marked](https://github.com/markedjs/marked) library with GitHub Flavored Markdown turned on. There is no account, no autosave to a server and no share link. You can copy the Markdown, download it as a `.md` file, or drop a `.md` or `.txt` file onto the text box.

The tool is free and supported by ads. It is not open source. The same site has separate pages for converting Markdown to HTML or PDF.

{% include tool-syntax-table.html %}
