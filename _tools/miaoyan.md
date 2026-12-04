---
title: MiaoYan
category: notes
description: "MiaoYan is a lightweight, native Swift Markdown notebook for Mac, iPhone, and iPad that stores notes as plain local files."
icon: miaoyan.png
website: https://miaoyan.app
syntax:
  - id: headings
    available: y
  - id: paragraphs
    available: y
  - id: line-breaks
    available: y
    notes: "Defaults to treating every newline as a line break. Switch to **GitHub Style** in **Settings > Editor** for standard CommonMark soft breaks."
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
    notes: "In PPT presentation mode, `---` also splits slides."
  - id: links
    available: y
    notes: "Also supports `[[wikilinks]]` with live title completion and clickable backlinks."
  - id: images
    available: y
    notes: "Supports local `i/` attachments, relative paths, and optional S3-compatible or Cloudflare R2 image upload."
  - id: tables
    available: y
  - id: fenced-code-blocks
    available: y
  - id: syntax-highlighting
    available: y
  - id: footnotes
    available: y
    notes: "Renders inline footnote popovers in preview."
  - id: heading-ids
    available: p
    notes: "Automatically generated from heading text. Custom `{#id}` syntax is not supported."
  - id: definition-lists
    available: n
  - id: strikethrough
    available: y
  - id: task-lists
    available: y
    notes: "Checkboxes can be toggled directly in both the editor and the preview."
  - id: emoji-cp
    available: y
  - id: emoji-sc
    available: n
  - id: highlight
    available: y
    notes: "Supports `==highlighted text==` syntax."
  - id: subscript
    available: p
    notes: "Supported via HTML `<sub>` tags or LaTeX math."
  - id: superscript
    available: p
    notes: "Supported via HTML `<sup>` tags or LaTeX math."
  - id: auto-url-linking
    available: y
  - id: disabling-auto-url
    available: y
  - id: html
    available: y
see-also:
  - name: MiaoYan GitHub repository (MIT)
    link: https://github.com/tw93/MiaoYan
  - name: MiaoYan on the App Store
    link: https://apps.apple.com/app/id6759252269
  - name: MiaoYan Markdown guides
    link: https://miaoyan.app/blog/
---

[MiaoYan](https://miaoyan.app) is a lightweight, native Swift Markdown notebook for macOS, iPhone, and iPad. Rather than storing notes in a proprietary database or bundling an Electron runtime, MiaoYan reads ordinary `.md` files straight from a local folder you choose, so your notes stay portable and sync with iCloud Drive, Dropbox, Nutstore, or git.

MiaoYan pairs a three-column note library (folders, note list, and editor) with a two-way synced split preview (`Cmd+\`), built-in KaTeX math and `\ce` chemistry, Mermaid, PlantUML, and Markmap diagrams, `[[wikilinks]]` with backlinks, `#tag` and `todo:` search filters, per-note version history, and a presentation mode that turns notes split with `---` into slides. The Mac app is free and open source under the MIT license via [GitHub](https://github.com/tw93/MiaoYan) or Homebrew (`brew install --cask miaoyan`), and a one-time universal [App Store](https://apps.apple.com/app/id6759252269) purchase covers Mac, iPhone, and iPad with Apple Handoff and no subscription.

{% include image.html file="/assets/images/tools/miaoyan.png" alt="MiaoYan split editor and preview interface on macOS" width="70" %}

MiaoYan uses `cmark-gfm` with GitHub Flavored Markdown extensions plus bundled KaTeX and diagram renderers.

{% include tool-syntax-table.html %}

### Presentation Mode and Export

You can turn any Markdown note into a slide deck by separating slides with `---` and opening Presentation Mode. MiaoYan also exports notes to HTML, PDF, and PNG images, and includes a `miao` command-line tool for creating, searching, and opening notes from the terminal.
