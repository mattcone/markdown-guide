---
title: Proseleaf
category: documents
description: "Proseleaf is a desktop Markdown editor for Windows and macOS with a live editor."
icon: proseleaf.png
website: https://proseleaf.com
syntax:
  - id: headings
    available: y
  - id: paragraphs
    available: y
    notes: "You only need to press the Return key once (not twice)."
  - id: line-breaks
    available: y
    notes: "In the live editor, press Shift-Return. In files, trailing spaces, a backslash, or a plain line break all produce a line break."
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
    notes: "Email addresses in angle brackets (`<me@example.com>`) aren't converted to links."
  - id: images
    available: y
    notes: "To insert images from your computer, paste them or drag them into the window. They're saved in an `assets` folder next to the document."
  - id: tables
    available: y
  - id: fenced-code-blocks
    available: y
  - id: syntax-highlighting
    available: y
  - id: footnotes
    available: y
  - id: heading-ids
    available: y
    notes: "Custom IDs are supported. Headings without a custom ID get one automatically in exported HTML."
  - id: definition-lists
    available: n
  - id: strikethrough
    available: y
    notes: "Use two tildes. A single tilde (`~text~`) is used for subscript."
  - id: task-lists
    available: y
  - id: emoji-cp
    available: y
  - id: emoji-sc
    available: y
  - id: highlight
    available: y
  - id: subscript
    available: y
  - id: superscript
    available: y
  - id: auto-url-linking
    available: y
  - id: disabling-auto-url
    available: y
  - id: html
    available: p
    notes: "Common HTML elements are rendered. Scripts and unsafe attributes are removed."
---

[Proseleaf](https://proseleaf.com) is a desktop Markdown editor for Windows and macOS, available on the Microsoft Store and the Mac App Store. It's a good fit for notes, documentation, and longer documents that you want to keep as plain Markdown files on your computer.

Proseleaf uses a live editor: formatting is applied as you type, and the Markdown syntax only appears around the cursor. Press **Ctrl-/** (**Command-/** on macOS) to switch to the source view. The cursor stays on the same words when you switch back and forth. When you save, Proseleaf only rewrites the parts of the file you changed, so the rest of your formatting stays exactly as you wrote it.

{% include image.html file="/assets/images/tools/proseleaf.png" alt="Proseleaf editor interface" width="70" %}

{% include tool-syntax-table.html %}

### Math and Diagrams

Proseleaf renders LaTeX math, Mermaid, and Graphviz diagrams directly in the document. Write them in fenced code blocks with the appropriate language identifier.

### Tabs and Split View

You can open several documents in tabs, put two of them side by side, and browse a folder of Markdown files from the sidebar.

### Export Options

Under **File**, you can export documents to HTML, PDF, and Microsoft Word format. Exported HTML files are self-contained and work offline.
