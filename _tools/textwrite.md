---
title: TextWrite
category: documents
description: "TextWrite is a keyboard-first Markdown editor with blocks you reorder and a live outline."
icon: textwrite.png
website: https://textwrite.app
syntax:
  - id: headings
    available: y
  - id: paragraphs
    available: y
  - id: line-breaks
    available: y
    notes: "Every line of a paragraph is shown as a line of its own, so pressing Shift-Return once is enough. Trailing spaces and `<br>` work too."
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
    notes: "Only the link's words are shown while you write. Switch to Markdown View to see or change the address."
  - id: images
    available: y
    notes: "Requires TextWrite Premium. A document with images can be saved as a TextPack, which keeps the text and its images in one file."
  - id: tables
    available: y
    notes: "Tables are edited as tables, with keys to add rows and columns."
  - id: fenced-code-blocks
    available: y
    notes: "To get the Code button on the toolbar, turn on **Code block** under **Settings > Functionality > Editor**."
  - id: syntax-highlighting
    available: n
    notes: "Code in a fenced code block is shown in one color. Markdown View can highlight the Markdown formatting syntax itself."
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
  - id: emoji-cp
    available: y
  - id: emoji-sc
    available: n
  - id: highlight
    available: p
    notes: "Highlights are available from the toolbar, but they are saved in TextWrite's own syntax, such as `[text]{background:{ color:yellow }}`. The `==text==` syntax isn't supported."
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
    notes: "Only `<u>` for underline and `<br>` for line breaks are supported. Other HTML is shown as text."
see-also:
  - name: TextWrite guide
    link: https://textwrite.app/guide
---

[TextWrite](https://textwrite.app) is a Markdown editor for macOS, Windows, and Linux. You write your text and choose its formatting with a keystroke or from the toolbar. Documents are saved as ordinary Markdown files.

The application comes in two versions. TextWrite Lite is free and covers writing in blocks you can reorder, a keyboard shortcut for every function, the outline, tables, Note Mode (a small window for quick notes), and opening and saving Markdown files. TextWrite Premium is a one-time purchase that adds other file formats such as Microsoft Word, PDF, and OpenDocument Text, styles for every element, images, a page view with printing, themes, and additional features.

{% include image.html file="/assets/images/tools/textwrite-editor.png" alt="TextWrite editor interface" width="70" %}

{% include tool-syntax-table.html %}

### Blocks

Every heading, paragraph, list item, task, quote, and table is a block. You can drag a block to another place, move it up or down with Option or Alt and the arrow keys, nest it with Tab, or change it into another kind of block with a keyboard shortcut.

### Outline

The headings of the document are listed beside the text as you write. You can click a heading to jump to it, drag it to move its whole section, or collapse it. With TextWrite Premium, you can also right-click a heading and turn on Focus, which temporarily hides everything except that section.

### Page View

Page View, part of TextWrite Premium, shows the document on sheets of paper, as it will be printed or saved as a PDF. You can keep writing in it as usual, choose the paper size and orientation, set the margins, and see where the pages break. Headers and footers are edited by clicking them on the page, and the first page can have its own. So what you see in TextWrite is what you get on paper.
