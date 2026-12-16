+++
title = "erdify-studio: Arrange Your ER Diagram, Keep It in Git"
authors = ["Fabian Clemenz"]
description = "Drag and drop for generated ER diagrams, with a layout file that lives in git and is checked in CI"
tags = ["python", "erd", "erdify", "erdify-studio", "ci", "open source"]
categories = ["programming", "open source"]
series = ["erdify"]
slug = "erdify-studio"
date = 2026-11-24T14:30:00+01:00
draft = false
+++
#### *or: Auto layout is great until you have 40 tables*

[erdify](/posts/erdify-1-0/) generates ER diagrams from your code. The content is always right, but the arrangement is up to the renderer. With five tables that's fine. With forty, the tables you want to see next to each other end up in opposite corners.

That matters, because erdify started with diagrams for [management and clients](/posts/sqlmodel-to-erd/). If you want to explain a data model to somebody, the arrangement is half of the explanation.

The usual way out is to redraw everything in draw.io. Then it looks good, and is outdated after the next migration.

**erdify-studio** is meant to give you both: the diagram comes from the code, the arrangement comes from you.

![Dragging tables in erdify-studio: the edges follow, then Save writes the layout file](/images/posts/erdify-studio-demo.gif)

## Try it

```bash
uvx erdify-studio ./src
```

This opens a canvas in your browser. Drag the tables where you want them and save with Ctrl/⌘+S. You don't need Node or a database, and the canvas is only served locally on `127.0.0.1`.

While it's open, the canvas follows your models: edit a class, and the diagram updates after about a second. Positions you haven't saved yet are kept.

For larger projects, there is one overview plus a separate diagram per group, for example per Django app or database schema.

## Only positions are stored

The important design decision is what ends up in the layout file:

```json
{
  "version": 1,
  "diagrams": {
    "_overview": {
      "enum:UserRole": [480, 0],
      "order": [0, 0],
      "user": [240, 0]
    }
  }
}
```

Names and coordinates, nothing else. Fields and relationships always come from erdify, so the layout can't contradict your models. The entries are sorted, with one per line, which keeps the diffs in a pull request small. And since tables are keyed by table name, renaming a Python class doesn't lose its position as long as the table name stays the same.

## When the schema changes

I added an `Invoice` model to the example and ran the check:

```bash
$ erdify-studio check ./src
erdify-layout.json: diagram '_overview': entity 'invoice' has no position
erdify-layout.json: diagram 'models': entity 'invoice' has no position
hint: run `erdify-studio place --auto` to place new entities and drop stale entries, or open `erdify-studio` to arrange them
```

It exits with `1`, so it works as a CI gate just like `erdify --check`. You can fix it in the canvas, or with one command:

```bash
erdify-studio place --auto ./src
```

New tables are placed next to related ones. Tables you have already placed are never moved.

As a pre-commit hook:

```yaml
repos:
  - repo: https://github.com/devsuit-berlin/erdify-studio
    rev: v0.2.0
    hooks:
      - id: erdify-studio-check
        args: [./src]
```

## SVGs for your documentation

Set an export directory, and studio writes one SVG per diagram, either on save or with `erdify-studio export`:

```toml
[tool.erdify-studio]
export_dir = "docs/erd"

[tool.erdify-studio.colors]
accent = "#4150aa"
header = "#192346"
```

The files are byte-identical on every machine, so `check` can tell you when a committed SVG is outdated. The colours are optional. You can try them out live in the canvas and copy the result as TOML.

## Status

erdify-studio is still **alpha**. Everything shown here works and the layout file format is versioned, but the Python API and the HTTP API may change before 1.0.

## Conclusion

Let the code decide what is in the diagram, and decide yourself where it goes. The documentation is at [erdify-studio.devsuit.io](https://erdify-studio.devsuit.io/), the code on [GitHub](https://github.com/devsuit-berlin/erdify-studio). Feedback and bug reports are very welcome.
