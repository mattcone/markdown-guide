---
title: Mardo
category: "documents"
description: "Mardo is a native macOS Markdown viewer, Finder Quick Look extension, and optional editor built on Core Text."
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
  - name: Mardo user guides
    link: https://mardo.app/help/
  - name: Mardo on GitHub
    link: https://github.com/FloofLogic/mardo
---

[Mardo](https://mardo.app) is a native macOS Markdown viewer, Finder Quick Look extension, and optional editor developed by Floof Logic. It renders ordinary local `.md` files directly on macOS Core Text with no WebView, Electron, or JavaScript runtime, and requires no vault, import step, or account.

The standalone reader, Finder Quick Look preview, Finder thumbnails, Follow Live Edits (live updates while external tools or AI coding agents save a file), Timewarp history scrubbing, Find, Outline, and local MCP viewing tools are free forever. An optional one-time Mardo Pro upgrade unlocks Rendered and Source editing as well as PDF and standalone HTML export.

{% include image.html file="/assets/images/tools/mardo.png" alt="Mardo native macOS Markdown viewer" %}

Mardo implements CommonMark 0.31.2 and GitHub Flavored Markdown extensions—including tables, task lists, strikethrough, footnotes, emoji shortcodes, callouts, native math typesetting, and Mermaid diagrams—across the app window, Finder Quick Look, PDF, and HTML export.

{% include tool-syntax-table.html %}
