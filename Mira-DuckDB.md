# Two rows expected. Two returned. One was wrong.

**Konrad Dabrowski · Independent QA · 27 December 2026**

I directed an AI-assisted investigation of [DuckDB issue #30630](https://github.com/duckdb/duckdb/issues/30630). The original report described a filter that could disagree with the values on screen. My question for a support team was simple. Would our usual count check notice?

[My technical reply and reproduction steps](https://github.com/duckdb/duckdb/issues/30630#issuecomment-8115707729) · [LinkedIn summary](https://www.linkedin.com/feed/update/urn:li:share:7542867747798458368/)

## A case that passes the count check

Imagine a report that should return the second record from each of two files. Row numbering starts at zero. Each file has two rows. A folder key and the row index share the name `file_row_number`.

| Physical record | Expected for row index 1 | DuckDB returned |
| --- | --- | --- |
| File 0, row 0 | No | No |
| File 0, row 1 | Yes | **No** |
| File 1, row 0 | No | **Yes** |
| File 1, row 1 | Yes | Yes |
| **Total** | **2** | **2** |

One valid record was missing. One unexpected record took its place. A check on the total alone would have accepted the report.

## What I checked

I used my private QA tool to compare records against synthetic data on Windows with DuckDB 2.0.1 and Python 3.12.9. Six Parquet files across three separate layouts contained 6,159 rows in total. The largest layout used three files with two row groups each. All inputs were unchanged by the queries.

| Configuration | Matching comparisons | Incorrect results with the expected count |
| --- | ---: | ---: |
| Hive partition and row index share a name | 7 of 21 | 3 |
| Automatic Hive detection with row index enabled | 7 of 21 | 3 |
| Row index only | 21 of 21 | 0 |
| Folder key only | 21 of 21 | 0 |
| Folder key and row index given distinct names | 63 of 63 | 0 |

Each of the first four configurations had seven filters per layout. In the last configuration I checked three sets of seven filters per layout, covering each field separately and both together. The same results were reproduced on two further runs. These are deliberately selected regression cases. They do not measure error rates in real deployments.

## What a support team can do

1. Confirm which value the report needs. A row’s position inside a file and the value in its folder name have different meanings.
2. When both are needed for a small, known file set, turn off automatic Hive partition inference for that read. Supply the verified folder key separately and give it a distinct name. Keep any other required partition information explicitly.
3. Before relying on the output, check individual record identities and repeated values against the source. Include a test where an incorrect selection would still have the expected count.

This is a local workaround. The upstream project owns the product fix. The trial does not establish performance on large file collections, other versions or a client environment.

**Attribution.** The original report belongs to its author. I directed the investigation. AI assisted with test design, execution, verification and writing. Only generated test data was used.

[Suggest another problem using a fictional example](https://github.com/ssap222-creator/konrad-dabrowski-/issues/1) · [Other work samples](README.md)
