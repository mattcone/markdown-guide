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
    notes: "Insert local PNG or JPEG files to include them in Word. Remote images load from their hosts unless blocked."
  - id: tables
    available: y
  - id: fenced-code-blocks
    available: y
  - id: syntax-highlighting
    available: y
    notes: "Add a supported language such as js or python to a fenced code block. Unrecognized languages and oversized blocks remain plain."
  - id: footnotes
    available: y
    notes: "Word uses linked notes by default. Native footnotes are optional for simple notes with one reference each."
  - id: heading-ids
    available: y
    notes: "IDs are generated automatically. Enable Extended Markdown for custom IDs such as {#results}."
  - id: definition-lists
    available: y
    notes: "Enable Extended Markdown and start each definition with a colon and a space."
  - id: strikethrough
    available: y
    notes: "Use double tildes in either mode. Extended Markdown reserves single tildes for subscripts."
  - id: task-lists
    available: y
    notes: "Checkboxes are read-only in the preview. Word exports use checkbox characters."
  - id: emoji-cp
    available: y
  - id: emoji-sc
    available: y
    notes: "Enable Extended Markdown for recognized shortcodes such as :rocket:."
  - id: highlight
    available: y
    notes: "Enable Extended Markdown and enclose text in double equals signs."
  - id: subscript
    available: y
    notes: "Enable Extended Markdown for H~2~O."
  - id: superscript
    available: y
    notes: "Enable Extended Markdown for x^2^."
  - id: auto-url-linking
    available: y
  - id: disabling-auto-url
    available: y
  - id: html
    available: p
    notes: "Enable Safe HTML for selected tags such as kbd, abbr and details. Scripts and iframes are excluded."
---

[MD Convert](https://mdconvert.co/) is a Markdown editor with a live preview. Open a Markdown file up to 2 MiB or paste text. The editor processes your document in the browser.

You can insert local images, preview LaTeX equations and check for conversion issues. Word exports preserve supported equations as editable math. To save a PDF, use the browser’s print dialog.

The Tools menu includes converters for HTML, EPUB and PowerPoint. You can also export tables to Excel, CSV or JSON, combine files, split a document by heading or convert several files into a ZIP archive.

The table describes the live preview. Extended Markdown and Safe HTML are separate settings, both off by default. Export formats vary in what they preserve.

{% include tool-syntax-table.html %}
