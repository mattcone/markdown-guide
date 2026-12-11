---
title: Mardo
category: "documents"
description: "Fast, free native macOS Markdown viewer with Quick Look, no WebViews. Launches faster than Apple's own NSTextView, opens 50 GiB files in less than 50 MB RAM with sub-13 ms jumps, and includes a powerful plugin API for customization."
icon: mardo.png
website: https://mardo.app
syntax:
  - id: headings
    available: y
  - id: paragraphs
    available: y
  - id: line-breaks
    available: y
    notes: "Supports two trailing spaces, trailing backslash (`\\`), and `<br>`."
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
    notes: "Native lexical syntax highlighting built in for 18 languages."
  - id: footnotes
    available: y
  - id: heading-ids
    available: n
  - id: definition-lists
    available: n
  - id: strikethrough
    available: y
  - id: task-lists
    available: y
  - id: emoji-cp
    available: y
  - id: emoji-sc
    available: y
    notes: "Supports GitHub-style `:name:` shortcodes through an embedded table."
  - id: highlight
    available: y
    notes: "Supports `==text==` highlight syntax."
  - id: subscript
    available: p
    notes: "Supports `<sub>` HTML tags; single-tilde `~text~` is reserved for GFM strikethrough."
  - id: superscript
    available: p
    notes: "Supports `<sup>` HTML tags."
  - id: auto-url-linking
    available: y
  - id: disabling-auto-url
    available: y
  - id: html
    available: p
    notes: "Raw HTML is kept inert and visible for safety (no WebView or script execution), with native rendering for GitHub-safe `<sub>`, `<sup>`, `<ins>`, HTML comments, and README hero blocks."
see-also:
  - name: Mardo plugin catalog
    link: https://mardo.app/plugins/
  - name: Mardo benchmarks
    link: https://mardo.app/benchmarks/
  - name: Mardo MCP guide
    link: https://mardo.app/mcp/
  - name: Mardo user guides
    link: https://mardo.app/help/
  - name: Mardo on GitHub
    link: https://github.com/FloofLogic/mardo
---

[Mardo](https://mardo.app) is a fast, free native macOS Markdown viewer with Finder Quick Look and no WebViews. It launches faster than Apple's own `NSTextView`, opens 50 GiB Markdown files in less than 50 MB RAM with sub-13 ms jumps, and works directly on ordinary local `.md` files with no vault, import step, or account.

Mardo is built for reading AI Markdown while it's being edited: it follows live saves in place without losing scroll position, scrubs recent revisions with Timewarp, works with Claude Code and Codex via local MCP for highlighting lines being written and collaborating on documents, and ships with a powerful isolated [plugin API](https://mardo.app/plugins/) for customization (sidebars, folder exploration, native canvas styling, live embeds, and Command Palette tools). Reading, Finder Quick Look, live reload, Timewarp, plugins, and MCP viewing tools are free forever; an optional one-time Mardo Pro upgrade adds editing and PDF/HTML export.

{% include image.html file="/assets/images/tools/mardo.png" alt="Mardo native macOS Markdown viewer" %}

Mardo implements CommonMark 0.31.2 and GitHub Flavored Markdown extensions, including tables, task lists, strikethrough, footnotes, emoji shortcodes, callouts, native math typesetting, and Mermaid diagrams, across the app window, Finder Quick Look, PDF, and HTML export.

{% include tool-syntax-table.html %}
