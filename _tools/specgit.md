---
title: specgit
category: "websites"
description: "specgit is a live visual web editor for Markdown docs, Canvas boards, and Obsidian Bases in GitHub."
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
    notes: "Supports standard Markdown links plus Obsidian `[[wiki links]]` and `[[Note#Heading]]` anchors."
  - id: images
    available: y
    notes: "Supports standard Markdown images and Obsidian `![[image]]` embeds up to 100 MB per file."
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
    notes: "Unrecognized syntax in untouched blocks is preserved byte for byte on save."
  - id: definition-lists
    available: n
    notes: "Unrecognized syntax in untouched blocks is preserved byte for byte on save."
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
    notes: "Single-tilde subscripts and inline `<sub>` tags in existing files are preserved byte for byte when untouched."
  - id: superscript
    available: n
    notes: "Inline `<sup>` tags in existing files are preserved byte for byte when untouched."
  - id: auto-url-linking
    available: y
  - id: disabling-auto-url
    available: y
  - id: html
    available: p
    notes: "Sanitized for preview safety; unrecognized HTML in untouched Markdown blocks is preserved byte for byte on save."
see-also:
  - name: specgit no-account playground
    link: https://specgit.com/try
  - name: specgit for Obsidian (MIT)
    link: https://github.com/fnfirst/specgit-obsidian
  - name: specgit MCP server setup
    link: https://specgit.com/mcp
---

[specgit](https://specgit.com) is a live visual web editor for Markdown files, Obsidian Canvas boards, and Obsidian Bases backed directly by GitHub repositories. Teams co-edit in a browser, inside Obsidian via the free open-source MIT plugin, or through connected MCP clients (Claude, ChatGPT, and Cursor), with weekly automatic browser updates and Zero Content Retention.

Saving writes a real Git commit to a review branch under your own GitHub identity, inline comments sync as pull request review threads, and publishing merges once branch protection and required reviews pass. specgit reuses original source bytes for every untouched block so edits produce clean minimal diffs without reformatting existing lists, callouts, wikilinks, Liquid tags, or frontmatter.

{% include image.html file="/assets/images/tools/specgit.png" alt="The specgit real-time collaborative visual Markdown editor on GitHub" %}

specgit supports CommonMark and GitHub Flavored Markdown alongside Obsidian syntax, including:

- Callouts (including custom titles and fold markers) and MkDocs admonitions
- Wikilinks (`[[Note]]`) and embeds (`![[file]]`)
- LaTeX math via KaTeX
- Inline Mermaid diagrams
- YAML frontmatter and interactive Obsidian Bases views (Table, Board, Cards, List, and Calendar)

{% include tool-syntax-table.html %}
