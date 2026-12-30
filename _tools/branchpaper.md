---
title: BranchPaper
category: "documents"
description: "Convert Markdown to PDF in your browser."
icon: branchpaper.png
website: https://branchpaper.com/markdown-to-pdf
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
    available: n
    notes: "The preview and PDF show the link text and omit the destination."
  - id: images
    available: n
    notes: "The converter displays the alt text and skips the image."
  - id: tables
    available: y
  - id: fenced-code-blocks
    available: y
  - id: syntax-highlighting
    available: n
  - id: footnotes
    available: n
  - id: heading-ids
    available: n
  - id: definition-lists
    available: n
  - id: strikethrough
    available: y
  - id: task-lists
    available: y
    notes: "Check boxes appear as symbols. Edit the Markdown to change their state."
  - id: emoji-cp
    available: p
    notes: "The direct download can render emoji in monochrome. Appearance depends on the fonts on your device."
  - id: emoji-sc
    available: n
  - id: highlight
    available: n
  - id: subscript
    available: n
    notes: "A single pair of tildes applies strikethrough."
  - id: superscript
    available: n
  - id: auto-url-linking
    available: n
    notes: "The PDF contains plain text. Some PDF readers make URLs clickable."
  - id: disabling-auto-url
    available: n
    notes: "The converter leaves bare URLs as plain text by default."
  - id: html
    available: n
    notes: "Raw HTML tags appear as text."
---

[BranchPaper](https://branchpaper.com/markdown-to-pdf) converts Markdown files to PDF in your browser. Paste Markdown or open a local file to preview the document. You can download a PDF on A4 or US Letter paper, or use the browser's print dialog to adjust the margins.

If a reader needs a web address, include the URL in the text. For example, a link written as `[Guide](https://www.markdownguide.org/)` appears in the PDF as “Guide”.

{% include tool-syntax-table.html %}
