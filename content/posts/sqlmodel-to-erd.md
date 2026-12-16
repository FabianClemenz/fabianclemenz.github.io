+++
title = "sqlmodel-to-erd: ER Diagrams Straight From Your Models"
authors = ["Fabian Clemenz"]
description = "A small tool that reads SQLModel classes and writes a PlantUML ER diagram, without a database and without importing your code"
tags = ["python", "sqlmodel", "erd", "plantuml", "open source", "erdify"]
categories = ["programming", "open source"]
series = ["erdify"]
slug = "sqlmodel-to-erd"
date = 2026-02-03T16:00:00+01:00
draft = false
+++
#### *or: The diagram in the wiki is lying to you*

> **Update (December 2026):** I added this post later, to document where the project started. The tool has been called **erdify** since May 2026 and can do a lot more today. To try it, use `uvx erdify` and read [the follow-up post](/posts/erdify-1-0/).

In many of our client projects at [devsuit](https://devsuit.de), we wanted an ER diagram of our models. Sometimes it was for management, sometimes for the client. Neither of them wants to read Python classes to understand how the data fits together, and they shouldn't have to.

The problem with such a diagram is that it goes stale quickly. Somebody draws it once, the next migration adds a column, and from then on it no longer matches the project.

The information is already there, though: it's in the models. So instead of drawing the diagram, we can generate it. That's what **sqlmodel-to-erd** does. It reads your [SQLModel](https://sqlmodel.tiangolo.com/) classes and writes a [PlantUML](https://plantuml.com/) diagram.

## Why not just ask the database?

There are two obvious ways to get a schema, and both need a running setup:

1. **Connect to the database.** You need a server, credentials and applied migrations. That's a lot of effort for a picture.
2. **Import the models.** You need all dependencies installed, and importing a module executes it, including everything that happens at import time.

sqlmodel-to-erd takes a third way: it parses the source files with `ast` from the Python standard library. Your code is read, but never executed. This also means the tool itself has no runtime dependencies.

## Example

Take these two models:

```python
from enum import Enum

from sqlmodel import Field, Relationship, SQLModel


class UserRole(Enum):
    ADMIN = "admin"
    USER = "user"


class User(SQLModel, table=True):
    id: int = Field(primary_key=True)
    name: str
    email: str = Field(index=True)
    role: UserRole = Field(default=UserRole.USER)

    orders: list["Order"] = Relationship(back_populates="user")


class Order(SQLModel, table=True):
    id: int = Field(primary_key=True)
    user_id: int = Field(foreign_key="user.id")
    total: float

    user: "User" = Relationship(back_populates="orders")
```

Point the tool at the directory. It searches for `models.py` files recursively:

```bash
sqlmodel-erd ./src/database -o erd.puml
```

The interesting part of the result (I left out the styling at the top):

```plantuml
enum UserRole << (E,#FFCC00) >> {
  ADMIN
  USER
}

entity "user" as User {
  primary_key(id) : int
  column(name) : str
  column(email) : str
  column(role) : UserRole = USER
}

entity "order" as Order {
  primary_key(id) : int
  foreign_key(user_id) : int
  column(total) : float
}

Order }o--|| User : "user_id"
```

Primary keys, foreign keys, enums, defaults and the relationship are all there. Fields inherited from base classes and mixins are resolved as well, and link tables for many-to-many relations are detected.

The output is plain text. You can commit it next to your models, and a schema change shows up in the pull request as a readable diff.

## The trade-off

Reading code without running it has a price: whatever is built at runtime is invisible. If you create models dynamically, the parser can't see them. For models written down as normal classes, which is most of them, this isn't a problem.

## What's next

Right now it supports SQLModel and nothing else. On the roadmap are:

* excluding tables by pattern
* SQLAlchemy
* Pydantic
* dataclasses

## Conclusion

A diagram nobody has to maintain is a diagram that can stay correct. The code is MIT licensed and lives on [GitHub](https://github.com/devsuit-berlin/erdify). If something is missing, please open an issue.
