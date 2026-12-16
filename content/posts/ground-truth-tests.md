+++
title = "Ground-Truth Tests: Stop Asking Your Parser If It Is Right"
authors = ["Fabian Clemenz"]
description = "Golden files only prove that your output didn't change. How comparing a parser with the real library found bugs that all other tests had missed"
tags = ["python", "testing", "pytest", "django", "sqlalchemy", "pydantic", "erdify"]
categories = ["programming", "testing"]
series = ["erdify"]
slug = "ground-truth-tests"
date = 2026-11-17T09:20:00+01:00
draft = false
+++
#### *or: All tests green, and the table name is still wrong*

[erdify](/posts/erdify-1-0/) reads Django, SQLAlchemy and Pydantic models without running them and draws an ER diagram. It had plenty of tests, and they were green. Then we compared its output with what Django really builds from the same models, and found ten bugs right away.

This article shows why the existing tests couldn't find them, and how to write one that can.

## The problem with golden files

A typical test for a tool like this looks like this: parse an input, compare the result with an expected file. There are two ways to get that expected file:

1. **You write it by hand.** Then it contains what *you think* is correct.
2. **You let the tool generate it** and commit the result. Then it contains whatever the tool did on that day, bugs included.

Both protect you from accidental changes, which is valuable. But neither tells you whether the output was ever right. If you misunderstood Django, your code and your test share the same misunderstanding.

## Ask somebody who knows

For a parser that imitates a library, there is an authority on what is correct: the library itself. Django knows exactly which table and which columns belong to a model. So the idea is simple:

1. Take one source file.
2. Let the parser **read** it.
3. Let the real library **execute** it.
4. Reduce both results to the same shape and compare them.

Nobody writes down an expectation anymore. The expectation is computed.

## Example

Two Django models:

```python
SOURCE = '''
from django.db import models


class Customer(models.Model):
    name = models.CharField(max_length=100)
    email = models.EmailField(unique=True)

    class Meta:
        app_label = "shop"


class OrderItem(models.Model):
    customer = models.ForeignKey(Customer, on_delete=models.CASCADE)
    note = models.TextField(null=True)

    class Meta:
        app_label = "shop"
'''
```

The reference side executes them. `isolate_apps` keeps the models out of the global app registry, and `_meta` tells us what Django made of them. No database is needed:

```python
import django
from django.conf import settings
from django.db import models
from django.test.utils import isolate_apps

settings.configure(INSTALLED_APPS=[])
django.setup()


def from_django(source):
    with isolate_apps():
        namespace = {"__name__": "shop.models"}
        exec(compile(source, "models.py", "exec", dont_inherit=True), namespace)
        found = [
            m for m in namespace.values()
            if isinstance(m, type) and issubclass(m, models.Model)
        ]
        return {
            m.__name__: {
                "table": m._meta.db_table,
                "columns": {
                    f.column: (f.primary_key, f.null)
                    for f in m._meta.local_concrete_fields
                },
            }
            for m in found
        }
```

Don't skip `dont_inherit=True`. Without it, the executed code inherits `from __future__ import annotations` from your test module, and suddenly behaves differently than in a real project. We ran into exactly that.

The other side uses the parser and returns the same shape:

```python
from erdify import parse_models_directory


def from_erdify(source, tmp_path):
    app = tmp_path / "shop"
    app.mkdir()
    (app / "models.py").write_text(source)
    entities, _ = parse_models_directory(app)
    return {
        name: {
            "table": e.table_name,
            "columns": {f.name: (f.is_primary_key, f.is_nullable) for f in e.fields},
        }
        for name, e in entities.items()
    }
```

And the test is one line:

```python
def test_matches_django(tmp_path):
    assert from_erdify(SOURCE, tmp_path) == from_django(SOURCE)
```

With erdify 1.4.2, from before we had these tests, it fails (shortened):

```text
{'OrderItem': {'table': 'order_item', ...}} != {'OrderItem': {'table': 'shop_orderitem', ...}}
```

The parser guessed `order_item`. Django lowercases the class name without an underscore and puts the app label in front. It's a small thing, but it was wrong for every Django model without an explicit `db_table`. With the current version, the test passes.

## Every library has its own authority

The same approach worked for everything else erdify reads:

| Source | Who knows the truth |
|---|---|
| Django | `Model._meta` |
| SQLAlchemy / SQLModel | `MetaData.tables` and `sqlalchemy.inspect()` |
| Pydantic | `Model.model_fields` |
| dataclasses | `dataclasses.fields()` |
| SQL | an in-memory SQLite database and its `PRAGMA` statements |

I like the SQL one in particular: `sqlite3` is part of the Python standard library, so a real database as reference costs no extra dependency.

SQLAlchemy turned up eleven more bugs. For SQL, a column declared as `TEXT NULL` was reported as not nullable. For Pydantic and dataclasses, `ClassVar` members were drawn as fields. I wouldn't have thought of writing a test for most of these.

## What we learned

**Reuse the inputs you already have.** The tests already contained dozens of small models as strings. The ground-truth tests collect all of them automatically, so every new regression test is also compared with the real library.

**Never skip silently.** Some inputs can't be compared, for example because Django rejects them. Each one is listed with a reason, and an unlisted one fails the test. Otherwise a broken test setup looks just like success.

**Use strict `xfail` for known bugs.** A known difference is marked with `xfail(strict=True)` and a link to its issue. As soon as somebody fixes the bug, the test fails until the marker is removed. The list can't get outdated.

**Validate the test data, too.** We also run Django's own system checks on the models. Test data that no real project could run proves nothing.

**Test several versions.** The truth can change between releases. CI compares against Django 5.2, 6.0 and 6.1.

## When does this make sense?

Whenever your code imitates something that already exists: parsers, importers, converters, a faster rewrite of an old function, a client-side copy of a server-side calculation. If there is an original, test against it.

It doesn't replace normal tests. The original can tell you what is correct, but not whether your error messages are helpful.

## Conclusion

A golden file answers "did something change?". A ground-truth test answers "is it right?". If your project has something like an original, the second question is much cheaper to answer than it sounds. The full version of these tests is on [GitHub](https://github.com/devsuit-berlin/erdify/tree/main/tests/ground_truth).
