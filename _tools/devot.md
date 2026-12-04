---
title: Devot
category: "notes"
description: "Devot is a local-first Markdown notes app for macOS and iOS."
icon: devot.png
website: https://devot.online
syntax:
  - id: headings
    available: y
  - id: paragraphs
    available: y
  - id: line-breaks
    available: y
    notes: "In addition to trailing whitespace, you can also use a trailing backslash or press the Return key once to achieve the same result."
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
    notes: "Typing `[[` searches notes and inserts a standard Markdown link using a `devot://note/` URL."
  - id: images
    available: y
    notes: "Local attachments are embedded in HTML and PDF exports; remote images render in preview and HTML export, and become links when printing or exporting to PDF."
  - id: tables
    available: y
  - id: fenced-code-blocks
    available: y
  - id: syntax-highlighting
    available: y
    notes: "Uses [highlight.js](https://highlightjs.org/) grammars in fenced code blocks up to 20,000 characters."
  - id: footnotes
    available: y
  - id: heading-ids
    available: p
    notes: "Automatically generated. There's no way to set custom heading IDs using Markdown syntax."
  - id: definition-lists
    available: n
  - id: strikethrough
    available: y
    notes: "Both `~~text~~` and `~text~` render as strikethrough."
  - id: task-lists
    available: y
  - id: emoji-cp
    available: y
  - id: emoji-sc
    available: y
  - id: highlight
    available: y
    notes: "Both `==text==` and the `<mark>` HTML tag are supported."
  - id: subscript
    available: n
    notes: "The Markdown syntax (`~text~`) is parsed as strikethrough. The [`sub` HTML tag](/extended-syntax/#subscript) is supported."
  - id: superscript
    available: n
    notes: "The [`sup` HTML tag](/extended-syntax/#superscript) is supported."
  - id: auto-url-linking
    available: y
  - id: disabling-auto-url
    available: y
  - id: html
    available: p
    notes: "HTML is sanitized for security using a GitHub-style allowlist (plus `<mark>` and `https` `<iframe>` embeds); scripts, inline styles, and event handlers are removed."
see-also:
  - name: Devot documentation
    link: https://devot.online/docs
  - name: Devot repository on GitHub
    link: https://github.com/devot-notes/devot
  - name: Devot Markdown dialect specification
    link: https://github.com/devot-notes/devot/blob/main/docs/specs/markdown-dialect.md
---

[Devot](https://devot.online) is a local-first Markdown note-taking application for macOS (macOS 15 or later, Apple Silicon and Intel) and iOS/iPadOS (iOS 26 or later). It stores notes locally in a SQLite database with offline full-text search, nested notebooks, tags, note statuses, templates, revision history, and no account requirement.

Notes can be mirrored two-way to a plain Markdown folder on disk, imported from Markdown, HTML, Obsidian, Notion, or Bear, and exported to Markdown, HTML, or PDF. Optional end-to-end encrypted sync runs through your own iCloud or a self-hosted relay. Prebuilt binaries include a 30-day trial (after which notes remain readable, searchable by keyword, and exportable) and unlock permanently with a one-time license; the source code is available under [FSL-1.1-MIT](https://github.com/devot-notes/devot/blob/main/LICENSE) and can be built from source without a license.

Devot uses [unified](https://unifiedjs.com/) ([remark](https://github.com/remarkjs/remark) and [rehype](https://github.com/rehypejs/rehype)) with GitHub Flavored Markdown (GFM), offering editor-only, split, preview, and inline Write modes. Beyond standard GFM, the preview supports YAML front matter, GitHub-style alerts (`> [!NOTE]`, `> [!TIP]`, `> [!IMPORTANT]`, `> [!WARNING]`, `> [!CAUTION]`), TeX math (`$...$`, `$$...$$`, and ```` ```math ```` blocks rendered as MathML), offline diagrams (Mermaid, PlantUML, and Markmap), and Mac plugins for additional block renderers and themes.

{% include tool-syntax-table.html %}
