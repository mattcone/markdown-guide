---
title: MushinDraft
category: "online editor"
description: "MushinDraft is an online Markdown editor with slides, read-aloud, and AI writing tools."
icon: mushindraft.png
website: https://markdown.ericperret.org/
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
    available: p
    notes: "Images hosted on other websites are blocked for privacy. You can paste or insert images from your computer (up to 2 MB each), and they’re embedded in the document."
  - id: tables
    available: y
  - id: fenced-code-blocks
    available: y
  - id: syntax-highlighting
    available: y
  - id: footnotes
    available: y
  - id: heading-ids
    available: y
    notes: "IDs aren’t generated automatically. You’ll need to add a custom ID to any heading you want to link to."
  - id: definition-lists
    available: y
  - id: strikethrough
    available: y
  - id: task-lists
    available: y
  - id: emoji-cp
    available: y
  - id: emoji-sc
    available: y
  - id: highlight
    available: y
  - id: subscript
    available: y
  - id: superscript
    available: y
  - id: auto-url-linking
    available: y
  - id: disabling-auto-url
    available: y
  - id: html
    available: y
    notes: "Scripts and form elements, like buttons and text fields, are removed."
see-also:
  - name: MushinDraft repository on GitHub
    link: https://github.com/humaknlght/markdownweb
---

[MushinDraft](https://markdown.ericperret.org/) is a free and open source online Markdown editor with a live preview. It loads right in your web browser, so there’s nothing to download and no account to create. Where it stands out is what you can do with a document after you’ve written it: present it as slides, listen to it, or see exactly what changed since an earlier version.

{% include image.html file="/assets/images/tools/mushindraft.png" alt="MushinDraft online Markdown editor with a live preview and a Mermaid diagram" %}

You can turn any Markdown file into a presentation without learning special syntax. Each first- and second-level heading starts a new slide. The read-aloud feature is useful for proofreading, since awkward sentences are easier to hear than to see. When you’re finished, you can export your Markdown to HTML, PDF, Word (DOCX), or RTF, or copy a link that contains the whole document. HTML and PDF are the best choices for documents with images, because the Word and RTF exports keep tables and Mermaid diagrams but replace other images with a text placeholder.

MushinDraft is also a good way to review Markdown files written by AI assistants like Claude, ChatGPT, and Gemini. If an assistant changes a file you have open from your computer, MushinDraft lets you know and can show the old and new versions side by side. There’s an optional skill that teaches AI assistants to open their documents in MushinDraft for you to review.

MushinDraft uses the [marked](https://github.com/markedjs/marked) Markdown processor and supports GitHub Flavored Markdown (GFM), Mermaid diagrams, GitHub-style alerts, and YAML front matter. LaTeX math isn’t supported.

By default, your documents never leave your device and aren’t sent to any server. Drafts are saved automatically in your browser. Your text only goes elsewhere if you choose to share it, save it to Google Drive or GitHub Gist, or use a cloud voice for read-aloud. You can also install MushinDraft as an app and use it offline. Some features depend on your browser: the AI tools for writing, rewriting, and proofreading run on your device and need a supported version of Chrome, and working directly with files and folders on your computer requires a desktop browser like Chrome or Edge.

{% include tool-syntax-table.html %}

### Support for Additional Syntax Elements

MushinDraft also supports abbreviations.

<table class="table table-bordered" style="font-size: 14px">
  <thead class="thead-light">
    <tr>
      <th>Element</th>
      <th>Markdown</th>
      <th>Rendered Output</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Abbreviation</td>
      <td><code>*[HTML]: Hyper Text Markup Language</code><br>
      <code>The HTML specification is maintained by the W3C.</code></td>
      <td>The <abbr title="Hyper Text Markup Language">HTML</abbr> specification
is maintained by the W3C.</td>
    </tr>
  </tbody>
</table>
