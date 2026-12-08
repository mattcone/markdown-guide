---
title: notePad++++
category: documents
description: "A macOS text editor with live Markdown preview beside the source."
icon: notepad4plus.webp
website: https://notepad-plus-plus-mac.com/en/
syntax:
  - id: headings
    available: y
    notes: "Both ATX and setext headings rendered in the sample."
  - id: paragraphs
    available: y
  - id: line-breaks
    available: y
    notes: "In the tested preview, a single newline also rendered as a line break."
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
    notes: "Inline and indented code rendered."
  - id: horizontal-rules
    available: y
  - id: links
    available: y
  - id: images
    available: y
    notes: "A relative path to a local PNG displayed in the preview."
  - id: tables
    available: y
    notes: "Pipe tables render in the preview and HTML. The DOCX export keeps the sample table as text."
  - id: fenced-code-blocks
    available: y
  - id: syntax-highlighting
    available: y
    notes: "The JSON fence was highlighted in the test."
  - id: footnotes
    available: p
    notes: "References and definitions render. A reference did not jump to its footnote in the tested preview. The HTML export had unmatched reference and return link targets."
  - id: heading-ids
    available: p
    notes: "Heading IDs are generated automatically. The `{#custom-id}` syntax appeared as ordinary text and did not set an ID."
  - id: definition-lists
    available: n
  - id: strikethrough
    available: y
    notes: "Both single and double tildes rendered as strikethrough in the sample."
  - id: task-lists
    available: y
  - id: emoji-cp
    available: y
  - id: emoji-sc
    available: n
    notes: "The shortcode `:joy:` stayed as text."
  - id: highlight
    available: n
    notes: "The tested `==highlight==` syntax stayed as text."
  - id: subscript
    available: n
    notes: "The tested `H~2~O` syntax rendered the number with strikethrough."
  - id: superscript
    available: n
    notes: "The tested `X^2^` syntax stayed as text."
  - id: auto-url-linking
    available: y
  - id: disabling-auto-url
    available: y
    notes: "Backticks keep a URL from being linked by rendering it as inline code."
  - id: html
    available: p
    notes: "The sanitized preview rendered inline tags such as `<em>`, `<strong>`, and `<kbd>`."
see-also:
  - name: notePad++++ Markdown guide
    link: https://notepad-plus-plus-mac.com/en/markdown-editor-for-mac-2026/
---

[notePad++++](https://notepad-plus-plus-mac.com/en/) is a macOS editor for local text and Markdown files. It can show rendered Markdown next to the source. With precise synchronization enabled, a line connects the active source line to the corresponding block in the preview.

{% include image.html file="/assets/images/tools/notepad4plus-source-preview.png" alt="A blue line connects the active Markdown line to its matching task in the preview" width="100" %}

{% include tool-syntax-table.html %}

The table was checked with the Markdown Guide [test document](https://github.com/mattcone/markdown-test) and additional heading and URL examples in the macOS App Store build 2.0.2 (42).

### Export Options

The following exports were generated from a saved Markdown document with Pro enabled. DOCX and static website export are Pro features.

| Format | Result in the test |
| --- | --- |
| HTML | A single HTML file containing the rendered text, table, and task list. The image retained its relative link, so it needs to be available at that path. |
| PDF | A two-page PDF containing the rendered table, task list, and image, with a navigable bookmark outline. The sample bookmark titles ended in `#`. |
| Long Image (PNG) | A single image of the rendered document, including the full sample table and local image. |
| Word (DOCX) | Text and the embedded local image were present. The task markers and pipe table came through as text. |
| Static Website | A folder with `index.html` and an `assets` directory containing a copy of the local image linked from the page. |
