---
title: FoliumText
category: "documents"
description: "FoliumText is a free Markdown viewer and editor for macOS, iOS, and iPadOS."
icon: foliumtext.png
website: https://foliumtext.bafaloukas.co.uk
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
    notes: "Images stored next to the document show once you open its folder in the sidebar. Remote images load only after you turn on **Load Remote Images**."
  - id: tables
    available: y
  - id: fenced-code-blocks
    available: y
  - id: syntax-highlighting
    available: y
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
    available: n
  - id: highlight
    available: n
  - id: subscript
    available: n
  - id: superscript
    available: n
  - id: auto-url-linking
    available: y
  - id: disabling-auto-url
    available: y
  - id: html
    available: p
    notes: "Common README HTML such as headings, paragraphs, links, images, and bold or italic text is rendered. Other HTML, such as tables, is shown as text."
see-also:
  - name: FoliumText on the App Store
    link: https://apps.apple.com/app/id6841567257
---

[FoliumText](https://foliumtext.bafaloukas.co.uk) is a free Markdown viewer and editor for macOS, iOS, and iPadOS. It opens existing Markdown files, like READMEs and documentation, and renders them with native views rather than a web page. You can edit the source with a live preview beside it on Mac and iPad, or one tap away on iPhone.

{% include image.html file="/assets/images/tools/foliumtext.png" alt="The FoliumText application with the Markdown source and its preview side by side." %}

FoliumText supports GitHub-style tables, task lists, and footnotes. It also renders math written between dollar signs with KaTeX and draws Mermaid diagrams, both offline. Documents can be exported to HTML and PDF.

{% include tool-syntax-table.html %}
