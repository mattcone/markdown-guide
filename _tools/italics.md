---
title: Italics
category: documents
description: "Italics is a Markdown viewer and editor that shows .md files as formatted documents you can read and edit in place."
icon: italics.png
website: https://useitalics.com
syntax:
  - id: headings
    available: y
  - id: paragraphs
    available: y
  - id: line-breaks
    available: y
    notes: "Use two trailing spaces or press Shift-Enter. Italics saves line breaks as a trailing backslash."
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
    notes: "Ctrl-click (Command-click on macOS) opens a link. Links to `#anchors` jump within the document."
  - id: images
    available: y
    notes: "Web images, and local images in the document's folder once the document is saved."
  - id: tables
    available: y
    notes: "Cells can be edited in place. Column alignment is supported."
  - id: fenced-code-blocks
    available: y
  - id: syntax-highlighting
    available: y
    notes: "Each code block has a language picker."
  - id: footnotes
    available: y
    notes: "Use **Insert > Footnote**."
  - id: heading-ids
    available: p
    notes: "Automatic GitHub-style heading IDs work for links. Custom heading IDs (`{#id}`) show as plain text."
  - id: definition-lists
    available: n
  - id: strikethrough
    available: y
  - id: task-lists
    available: y
    notes: "Checkboxes are clickable."
  - id: emoji-cp
    available: y
  - id: emoji-sc
    available: y
    notes: "Shortcodes like `:+1:` are shown as the emoji. The file keeps the shortcode."
  - id: highlight
    available: n
  - id: subscript
    available: p
    notes: "The HTML sub tag works (**Format > Subscript**). `H~2~O` is shown as strikethrough, as on GitHub."
  - id: superscript
    available: p
    notes: "The HTML sup tag works (**Format > Superscript**). `X^2^` is shown as typed."
  - id: auto-url-linking
    available: y
  - id: disabling-auto-url
    available: y
  - id: html
    available: p
    notes: "Italics renders the HTML sub, sup, ins, br, img and picture tags, named anchors and comments. Other HTML is shown as source and saved unchanged."
see-also:
  - name: Italics website
    link: https://useitalics.com
---

[Italics](https://useitalics.com) is a Markdown viewer and editor for Windows and macOS. It opens `.md` files as formatted documents that you can read, print and edit in place, without seeing the Markdown syntax. It's a good fit for people who receive Markdown files, for example from ChatGPT or Claude, and want to work with them the way they would in a word processor. Reading is free; editing is free for 14 days and then needs a license.

{% include tool-syntax-table.html %}
