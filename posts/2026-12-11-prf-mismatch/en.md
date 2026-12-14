---
title: PRF Mismatch
---

In my Mercury project, analyzing Brazil's PRF highway accident data, the municipality comes by name, without the IBGE code.

Matching name plus state worked for 277,187 out of 278,103 rows: 99.67%. It makes you want to celebrate and move on.

Except the remaining 0.33% are 916 accidents concentrated in 11 names. Most of them are municipalities that exist, just spelled differently or under an old name. One of them alone accounts for 376 rows.

In other words: it is not scattered noise. It is specific places disappearing from the map, always the same ones.

Two rules came out of this: never match by name alone (there are homonyms across states) and keep an alias table, watching the unmatched percentage as a quality metric.

Have you ever looked at a "just 0.3%" that was hiding a real problem?

![Dashboard showing 99.67% matched rows (277,187 of 278,103) and the 916 unmatched accidents concentrated in municipalities like Santo Antônio do Leverger, Muquém de São Francisco, and Açu](./prf-mismatch-en.png)
