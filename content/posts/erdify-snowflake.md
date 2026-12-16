+++
title = "ER Diagrams for Snowflake, Without a Connection"
authors = ["Fabian Clemenz"]
description = "How to draw an ER diagram of a Snowflake schema with erdify, from a GET_DDL export or a dbt project"
tags = ["snowflake", "dbt", "sql", "erd", "data warehouse", "open source", "erdify"]
categories = ["programming", "open source"]
series = ["erdify"]
slug = "erdify-snowflake"
date = 2026-12-16T13:30:00+01:00
draft = false
+++
#### *or: The foreign keys nobody declared*

[erdify](/posts/erdify-1-0/) started with Python models. But the data people want explained often doesn't live in an application database, it lives in a warehouse. erdify now officially supports **Snowflake**, and there are two ways to get your diagram.

As with everything else in erdify, it never connects to anything. It reads files you export, so it needs no Snowflake account, role or credentials.

## Which way to use

| | `GET_DDL` export | dbt project |
|---|---|---|
| Use it when | your schema declares its foreign keys, or dbt doesn't build it | dbt builds your schema |
| Input | `schema.sql` | `target/manifest.json` |
| Relationships come from | declared foreign keys | dbt tests and constraints |
| Install | `erdify[sql]` | `erdify` |

## Option 1: GET_DDL

Snowflake can export the definition of a whole schema. Run this in a worksheet and save the result as `schema.sql`:

```sql
SELECT GET_DDL('SCHEMA', 'SHOP.CORE', TRUE);
```

For this example, I use a small schema with two standard tables and a dynamic table:

```sql
create or replace TABLE SHOP.CORE.CUSTOMER (
	ID NUMBER(38,0) NOT NULL autoincrement start 1 increment 1 noorder,
	NAME VARCHAR(16777216) NOT NULL,
	EMAIL VARCHAR(16777216),
	CREATED_AT TIMESTAMP_NTZ(9),
	primary key (ID)
);
create or replace TABLE SHOP.CORE.ORDERS cluster by (ORDERED_AT)(
	ID NUMBER(38,0) NOT NULL,
	CUSTOMER_ID NUMBER(38,0) NOT NULL,
	TOTAL NUMBER(10,2),
	ORDERED_AT TIMESTAMP_NTZ(9),
	DETAILS VARIANT,
	primary key (ID),
	foreign key (CUSTOMER_ID) references SHOP.CORE.CUSTOMER(ID)
);
create or replace dynamic table SHOP.CORE.CUSTOMER_REVENUE(
	CUSTOMER_ID,
	REVENUE
) target_lag = '1 hour' refresh_mode = AUTO initialize = ON_CREATE warehouse = WH
 as select CUSTOMER_ID, sum(TOTAL) as REVENUE from SHOP.CORE.ORDERS group by CUSTOMER_ID;
```

Then tell erdify which SQL dialect it is reading:

```bash
uvx --from 'erdify[sql]' erdify schema.sql --sql-dialect snowflake --format mermaid
```

The result:

```text
erDiagram
    CUSTOMER {
        decimal_38_0 ID PK
        varchar_16777216 NAME
        varchar_16777216 EMAIL "nullable"
        timestampntz_9 CREATED_AT "nullable"
    }
    ORDERS {
        decimal_38_0 ID PK
        decimal_38_0 CUSTOMER_ID FK
        decimal_10_2 TOTAL "nullable"
        timestampntz_9 ORDERED_AT "nullable"
        variant DETAILS "nullable"
    }
    CUSTOMER_REVENUE {
        unknown CUSTOMER_ID "nullable"
        unknown REVENUE "nullable"
    }
    ORDERS }o--|| CUSTOMER : "CUSTOMER_ID"
```

Standard, dynamic and hybrid tables are supported, including tables created with `AS SELECT`, `CLONE` or `LIKE`. The columns of the dynamic table are `unknown` because the export doesn't contain their types.

## The catch: missing foreign keys

Snowflake doesn't enforce foreign keys on standard tables. You can declare them, but nothing happens if you don't, so many warehouses simply don't have any. The export of such a schema gives you a lot of boxes and no lines between them.

erdify doesn't guess here. If a relationship isn't declared, it isn't drawn. But there is often another place where it is written down.

## Option 2: dbt

If you build your warehouse with [dbt](https://www.getdbt.com/), you probably test your relationships:

```yaml
models:
  - name: orders
    columns:
      - name: customer_id
        data_tests:
          - relationships:
              arguments:
                to: ref('customer')
                field: id
```

(On dbt versions before 1.10.5, leave out `arguments:` and put `to` and `field` directly below `relationships`.)

That is everything a foreign key would tell us. erdify reads these tests, as well as dbt constraints, from the manifest:

```bash
dbt docs generate
uvx erdify target/manifest.json -o docs/erd.puml
```

Primary keys work the same way: erdify uses the `primary_key` constraint or, without one, the column tested as both `unique` and `not_null`.

`dbt docs generate` connects to Snowflake with your own profile and also writes a `catalog.json`, which contains all columns and their real types. If you don't want that connection, `dbt parse` is enough. You then only see the columns described in your YAML files. With dbt 2, add `--write-catalog` to `dbt docs generate`.

Large projects can be narrowed down by tag, folder or package:

```bash
uvx erdify target/manifest.json --dbt-select tag:mart -o docs/erd.puml
```

## Keeping it up to date

`--check` works here too, and your CI doesn't need access to Snowflake for it. A committed `schema.sql` or a manifest from `dbt parse` is enough.

One pitfall with dbt: generate the diagram the same way everywhere. If you have a `catalog.json` on your machine and CI doesn't, the two diagrams differ and the check fails.

And if you want to arrange the tables yourself, [erdify-studio](/posts/erdify-studio/) reads both inputs as well. For a `GET_DDL` export, install `erdify-studio[sql]`. For dbt projects, you need version 0.2.2 or newer.

## Conclusion

If your schema declares its foreign keys, use `GET_DDL`. If dbt builds it, use the manifest, because your tests know more about the relationships than the warehouse does. More details are in the [Snowflake documentation](https://erdify.devsuit.io/frameworks/snowflake/).
