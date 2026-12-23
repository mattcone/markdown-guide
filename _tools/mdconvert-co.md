---
title: MD Convert
category: "online editor"
description: "MD Convert (mdconvert.co) exports Markdown to Word or PDF."
icon: mdconvert-co.png
website: https://mdconvert.co/
syntax:
  - id: headings
    available: y
  - id: paragraphs
    available: y
  - id: line-breaks
    available: y
    notes: "End a line with two spaces or a backslash for a hard break."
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
    notes: "The preview loads remote images from their hosts. Word exports use a placeholder with the alt text."
  - id: tables
    available: y
  - id: fenced-code-blocks
    available: y
  - id: syntax-highlighting
    available: n
    notes: "The preview displays fenced code without syntax coloring."
  - id: footnotes
    available: y
    notes: "Word exports place linked notes at the end of the document."
  - id: heading-ids
    available: p
    notes: "The preview generates IDs automatically. Custom IDs such as `{#custom-id}` appear as text."
  - id: definition-lists
    available: n
  - id: strikethrough
    available: y
  - id: task-lists
    available: y
    notes: "Checkboxes are read-only in the preview. Word exports use checkbox characters."
  - id: emoji-cp
    available: y
  - id: emoji-sc
    available: n
  - id: highlight
    available: n
  - id: subscript
    available: n
    notes: "Single tildes apply strikethrough."
  - id: superscript
    available: n
  - id: auto-url-linking
    available: y
  - id: disabling-auto-url
    available: y
  - id: html
    available: n
    notes: "Raw HTML tags are removed. Text inside them can remain."
---

[MD Convert](https://mdconvert.co/) is a browser-based Markdown editor with a live preview. You can open a Markdown file up to 2 MB or paste text into the editor. The editor processes the document in your browser.

You can copy the formatted preview, download a Word document (.docx), or use the browser’s print dialog to save a PDF. Supported LaTeX equations become editable equations in Word.

The table describes the live preview. Some elements appear differently in exported documents.

{% include tool-syntax-table.html %}
