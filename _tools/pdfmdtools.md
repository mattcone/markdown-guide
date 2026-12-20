---
title: PDFMDTools
category: "online editor"
description: "Edit Markdown and review PDF page breaks in your browser."
icon: pdfmdtools.png
website: https://pdfmdtools.com/markdown-to-pdf
syntax:
  - id: headings
    available: y
    notes: "The PDF retained all six heading levels. Levels four through six used the same bold style."
  - id: paragraphs
    available: y
  - id: line-breaks
    available: y
    notes: "Two trailing spaces and a trailing backslash both produced a line break."
  - id: bold
    available: y
  - id: italic
    available: y
  - id: blockquotes
    available: p
    notes: "Nested quotes appeared at the same depth in the PDF."
  - id: ordered-lists
    available: p
    notes: "The PDF kept the nested item number but lost its indentation."
  - id: unordered-lists
    available: p
    notes: "Nested bullets aligned with the outer bullets in the PDF."
  - id: code
    available: y
  - id: horizontal-rules
    available: y
  - id: links
    available: y
    notes: "The PDF included link annotations for the web and email addresses."
  - id: images
    available: p
    notes: "The sample image appeared in the preview and HTML. Its host blocked embedding in the PDF, which linked to the original. Selecting a local copy under PDF images embedded the picture."
  - id: tables
    available: y
  - id: fenced-code-blocks
    available: y
  - id: syntax-highlighting
    available: p
    notes: "The preview highlighted JSON. The HTML retained token classes, but the standalone file and PDF lacked the preview colors."
  - id: footnotes
    available: p
    notes: "Simple notes appeared at the end. Continuation paragraphs in a longer note became a separate code block. PDF note links pointed to the website."
  - id: heading-ids
    available: n
    notes: "The custom ID appeared as literal text."
  - id: definition-lists
    available: n
  - id: strikethrough
    available: p
    notes: "The preview and HTML showed the strike. The PDF kept only the text."
  - id: task-lists
    available: y
    notes: "The preview and HTML used checkboxes. The PDF used [x] for completed tasks and [ ] for open tasks."
  - id: emoji-cp
    available: p
    notes: "The coffee emoji appeared in the preview and HTML but was missing from the PDF."
  - id: emoji-sc
    available: n
  - id: highlight
    available: n
  - id: subscript
    available: n
    notes: "Single tildes produced strikethrough in the preview."
  - id: superscript
    available: n
  - id: auto-url-linking
    available: y
  - id: disabling-auto-url
    available: y
    notes: "Wrapping a URL in backticks prevented automatic linking."
  - id: html
    available: p
    notes: "Inline em and strong tags worked in the test. Other HTML elements were not tested."
---

[PDFMDTools](https://pdfmdtools.com/markdown-to-pdf) is a browser-based Markdown editor with HTML and PDF export. Paste Markdown or open a local Markdown file to see a live preview. You can choose the paper size and margins and start each second-level heading on a new page.

Select **Review PDF** to check the actual pages before downloading. For example, if a table wraps unexpectedly, select an outlined row in the PDF to find the corresponding line in the editor.

The table below covers the live preview and both exports. A rating of *Partial* can indicate a difference between formats. In the [Markdown Guide test document](https://github.com/mattcone/markdown-test), the remote image required a local copy for PDF export.

{% include tool-syntax-table.html %}
