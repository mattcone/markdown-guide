---
title: Craft Markdown
category: "online viewer"
description: "A free online viewer for reading Markdown files in your browser."
icon: craft-markdown.png
website: https://www.craftmarkdown.com/markdown-viewer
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
    notes: "Images load from their web address. Relative paths to files on your computer don't load."
  - id: tables
    available: y
  - id: fenced-code-blocks
    available: y
  - id: syntax-highlighting
    available: y
  - id: footnotes
    available: n
  - id: heading-ids
    available: p
    notes: "Automatically generated. There's no way to set custom heading IDs."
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
    notes: "Use the `<mark>` HTML tag instead."
  - id: subscript
    available: n
    notes: "Text between single tildes is shown as strikethrough. Use the `<sub>` HTML tag instead."
  - id: superscript
    available: n
    notes: "Use the `<sup>` HTML tag instead."
  - id: auto-url-linking
    available: y
  - id: disabling-auto-url
    available: y
  - id: html
    available: p
    notes: "Some HTML is removed for security, including `<script>`, `<style>`, `<form>` and `<iframe>`."
---

[Craft Markdown](https://www.craftmarkdown.com/markdown-viewer) has a free online viewer that shows a Markdown file as a formatted document. Files are read in the browser and aren't uploaded, and no account is required. The site uses Google Analytics.

The viewer supports GitHub Flavored Markdown, including tables, task lists, and strikethrough. It also displays math written in LaTeX and Mermaid diagrams.

{% include image.html file="/assets/images/tools/craft-markdown.png" alt="Markdown document in the Craft Markdown viewer" %}

{% include tool-syntax-table.html %}
