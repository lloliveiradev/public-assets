---
title: Pre-aggregation
---

Studying data warehousing in grad school, I read the classic logic: in the facts and dimensions model, you accept redundancy and precomputed values so you do not pay for expensive joins at query time.

I related immediately because it is the same logic behind the materialized views I use in ClickHouse: pre-aggregate on write so queries read only a fraction of the rows day to day.

A decades-old idea, with a very powerful new engine. A lot of modern optimization is old fundamentals applied well.

Normalize or pre-aggregate: where do you draw the line?

![Illustrative diagram comparing a star schema (fact and dimensions) with the drop in rows read in a pre-aggregated table from 50,000,000 to 10,000](./pre-agg-en.png)
