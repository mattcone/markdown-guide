---
title: specgit
category: "websites"
description: "specgit is a real-time collaborative visual Markdown editor built directly on GitHub repositories."
icon: specgit.png
website: https://specgit.com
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
    notes: "Supports both standard reference footnotes and inline footnotes."
  - id: heading-ids
    available: n
  - id: definition-lists
    available: n
  - id: strikethrough
    available: y
  - id: task-lists
    available: y
    notes: "Includes custom Obsidian task statuses such as [/] and [-]."
  - id: emoji-cp
    available: y
  - id: emoji-sc
    available: n
  - id: highlight
    available: y
  - id: subscript
    available: n
    notes: "Single-tilde subscripts in existing files are preserved byte for byte when untouched."
  - id: superscript
    available: n
  - id: auto-url-linking
    available: y
  - id: disabling-auto-url
    available: y
  - id: html
    available: y
see-also:
  - name: specgit no-account playground
    link: https://specgit.com/try
  - name: specgit for Obsidian (MIT)
    link: https://github.com/fnfirst/specgit-obsidian
  - name: specgit MCP server setup
    link: https://specgit.com/mcp
---

[specgit](https://specgit.com) is a real-time collaborative visual Markdown editor built directly on GitHub repositories. Teams edit Markdown documents, Obsidian Canvas boards, and Obsidian Bases files in a browser, inside Obsidian via the free open-source MIT plugin, or through connected MCP clients (Claude, ChatGPT, and Cursor) without learning Git.

Saving commits to a review branch, inline comments map to GitHub pull request review threads, and publishing merges once branch protection and required reviews pass. specgit reuses original source bytes for every untouched block so one-word edits produce clean one-line diffs without reformatting existing lists, callouts, or wikilinks.

{% include image.html file="/assets/images/tools/specgit.png" alt="The specgit real-time collaborative visual Markdown editor on GitHub" %}

specgit supports CommonMark and GitHub Flavored Markdown alongside Obsidian syntax, including:

- Callouts (including custom titles and fold markers)
- Wikilinks (`[[Note]]`) and embeds (`![[file]]`)
- LaTeX math via KaTeX
- Inline Mermaid diagrams
- YAML frontmatter

{% include tool-syntax-table.html %}
