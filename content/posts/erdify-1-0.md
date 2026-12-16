+++
title = "erdify 1.0: Five Frameworks, One Diagram"
authors = ["Fabian Clemenz"]
description = "sqlmodel-to-erd became erdify: what changed on the way to 1.0, and how to keep an ER diagram in sync with your code in CI"
tags = ["erdify", "Python", "Django", "Databases", "CI", "Open Source"]
images = ["images/posts/erdify-frameworks.png"]
categories = ["Programming", "Open Source"]
series = ["erdify"]
slug = "erdify-1-0"
date = 2026-10-26T12:00:00+01:00
draft = false
+++
#### *or: A name that only fits one framework is a bad name*

In February, [sqlmodel-to-erd](/posts/sqlmodel-to-erd/) could do one thing: turn SQLModel classes into a PlantUML diagram. Today its successor **erdify** reaches version 1.0. Here is what happened in between, and how to use it to keep your diagrams honest.

If you just want to try it:

```bash
uvx erdify ./src/database -o erd.puml
```

## From one framework to five

The old name stopped making sense the moment other frameworks were on the roadmap, so the project was renamed in May. The first release on PyPI followed in June. erdify now reads:

* SQLModel
* SQLAlchemy 2.0
* Django ORM
* Pydantic
* dataclasses

The same schema gives you the same diagram, no matter which of them you use:

![The same User and Order schema in SQLModel, SQLAlchemy, Django, Pydantic and dataclasses, all producing one ER diagram](/images/posts/erdify-frameworks.png)

Pydantic models and dataclasses don't know about keys. With `--infer-keys`, erdify derives them from the names: `id` becomes the primary key, `user_id` a foreign key to `user`.

If there are no Python models at all, the optional `erdify[sql]` extra reads `CREATE TABLE` statements from `.sql` files:

```bash
uvx --from 'erdify[sql]' erdify schema.sql -o erd.puml
```

What hasn't changed: no database connection, no import of your code, and no runtime dependencies in the core package.

## Diagrams where people read them

PlantUML is nice, but it has to be rendered first. GitHub and GitLab render Mermaid directly in Markdown, so erdify can write that too, along with JSON and a standalone HTML page.

With `--inject`, the diagram goes straight into an existing Markdown file. Put two markers into your README:

```markdown
<!-- erdify:start -->
<!-- erdify:end -->
```

and let erdify fill the space between them:

```bash
erdify ./src/database --inject README.md
```

Only the part between the markers is rewritten.

## Keeping it in sync

Generating a diagram is the easy half. The harder half is remembering to do it again. That's what `--check` is for: it generates the diagram in memory, compares it with the committed file and writes nothing.

I added one column to a model without regenerating the diagram. This is what happens:

```bash
$ erdify ./src/database --format mermaid -o erd.mmd --check
Error: generated mermaid ERD differs from erd.mmd. Re-run erdify to update it.
```

The exit code is `1`, so the CI job fails. The same check is available as a [pre-commit](https://pre-commit.com/) hook:

```yaml
repos:
  - repo: https://github.com/devsuit-berlin/erdify
    rev: v1.0.0
    hooks:
      - id: erdify-check
        args: [./src/database, -o, docs/erd.puml]
```

To avoid repeating the options everywhere, put them into your `pyproject.toml`:

```toml
[tool.erdify]
title = "My Database"
output = "docs/erd.puml"
exclude = ["AuditLog"]
```

## One breaking change worth knowing

Since 0.13, a run that finds no tables exits with `1` and writes nothing. Before that, erdify wrote an empty diagram and reported success. Move your models to another file, and a CI job could have replaced a good diagram with an empty one without anybody noticing. If an empty result is fine for you, use `--allow-empty`.

## What 1.0 means

Functionally, 1.0 is identical to 0.16. The difference is a promise: CLI flags, exit codes, configuration keys, hook ids, the public Python API and the JSON schema only break in a major release. The details are in the [stability policy](https://erdify.devsuit.io/stability/).

## When to use something else

erdify only sees what is written in the source. If your models are built at runtime, a tool that imports them will give you a better result. The documentation has an honest [comparison](https://erdify.devsuit.io/comparison/) with the alternatives.

## Conclusion

Generate the diagram, commit it, and let CI complain when it's outdated. After that, you don't have to think about it anymore. The documentation is at [erdify.devsuit.io](https://erdify.devsuit.io/), the code on [GitHub](https://github.com/devsuit-berlin/erdify).
