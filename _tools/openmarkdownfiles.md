---
title: "Open\u200BMark\u200Bdown\u200BFiles" # Allow wrapping in the narrow tool sidebar.
category: "online editor"
description: "Preview local images and check wide tables before printing."
icon: openmarkdownfiles.png
website: https://openmarkdownfiles.com/
syntax:
  - id: headings
    available: y
    notes: "The preview shifts headings down one level, so levels five and six look alike. The HTML export preserves all six levels."
  - id: paragraphs
    available: y
  - id: line-breaks
    available: y
    notes: "End a line with two spaces or a backslash."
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
    available: p
    notes: "An HTTPS link with a text label works in the preview and PDF. The offline HTML file keeps only the label. URLs and email addresses in angle brackets appear as plain text."
  - id: images
    available: p
    notes: "You can open local images with the document or select them individually. Remote images are blocked."
  - id: tables
    available: y
  - id: fenced-code-blocks
    available: y
  - id: syntax-highlighting
    available: y
    notes: "Tested with a fenced JSON block."
  - id: footnotes
    available: n
  - id: heading-ids
    available: n
  - id: definition-lists
    available: n
  - id: strikethrough
    available: y
    notes: "Both single and double tildes work."
  - id: task-lists
    available: y
    notes: "The checkboxes are read-only. Edit the Markdown to change their state."
  - id: emoji-cp
    available: y
  - id: emoji-sc
    available: n
  - id: highlight
    available: n
  - id: subscript
    available: n
    notes: "In `H~2~O`, the 2 is struck through."
  - id: superscript
    available: n
  - id: auto-url-linking
    available: n
  - id: disabling-auto-url
    available: y
    notes: "Backticks display the URL as code. Bare URLs are already plain text."
  - id: html
    available: n
    notes: "HTML tags appear as literal text."
---

[OpenMarkdownFiles](https://openmarkdownfiles.com/) is a free Markdown editor that runs in a web browser. You can paste text or open a Markdown file. If a README links to pictures in an images folder, open the project folder so the preview can find them. Files stay in your browser.

Before printing a wide table, switch between portrait and landscape to check the last column. The Cards option stacks the fields in each row. That makes one record easier to read on a narrow page, but it takes more space to compare rows.

{% include image.html file="/assets/images/tools/openmarkdownfiles.png" alt="A landscape print preview showing all eight columns of a deployment table, including the rollback window." %}

Use the browser's print dialog to save a PDF. Match the paper size, orientation, and margins to the preview. You can also export a single HTML file with local images embedded. The PDF preserves labeled HTTPS links, while the offline HTML file shows just the link text.

{% include tool-syntax-table.html %}
