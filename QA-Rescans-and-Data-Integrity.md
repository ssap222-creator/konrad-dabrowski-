# Six rows in, six rows out. Which records changed?

**Konrad Dabrowski · Independent QA · 1 January 2027**

A support team receives an export with the right number of tickets. The totals for each category also match. Can they route the tickets safely?

| Ticket | Expected label | Exported label | Decision |
| --- | --- | --- | --- |
| `007` | delivery | returns | Review the routing |
| `008` | returns | delivery | Review the routing |

The other four lines were unchanged. A count by ticket or by category would pass. Comparing each ticket with its assigned label caught both changes.

## 1. Can an export be trusted?

I used a six-line fictional English and Polish reference file. One record legitimately had two labels. The checks treated leading zeros and accents as significant, allowed changes in row order and preserved the number of copies of each record.

| Test | Expected outcome | Observed across two CSV delimiters |
| --- | --- | --- |
| Original file and reordered rows | Accept both | 4 of 4 accepted |
| Missing record replaced by a duplicate, two labels swapped, lost leading zero, lost accent, dropped second label, extra line | Flag every altered export | 12 of 12 flagged |

**Decision for the support team** — Hold the affected records, compare them with the agreed reference and repeat the check on a corrected export. The exercise tests fidelity to a reference. A human reviewer still needs to decide whether the original labels are appropriate.

## 2. Can two different IDs turn into one?

In a local Ray Data experiment, the result kept all six rows and the single null. The number of distinct non-null IDs fell from four to three.

| ID | Expected copies | Observed copies |
| --- | ---: | ---: |
| `9007199254740992` | 1 | 3 |
| `9007199254740993` | 2 | 0 |

I checked **40 combinations** of values, input order, conversion settings and ways of adding a block. Eight showed a type or value difference. In four of those, distinct IDs collapsed, including the corresponding negative values. All 40 Arrow-only controls preserved the expected values and counts.

An earlier contributor had already raised rounding. My follow-up shows how to detect the loss of a distinct key, even when the file looks complete. The test used released components on Windows with Ray 2.61.0, pandas 3.1.2 and PyArrow 26.0.1. I applied the proposed conversion order locally. The PR branch and distributed execution remain untested.

[My regression example on Ray #68775](https://github.com/ray-project/ray/pull/68775#issuecomment-8293805062) · [Earlier discussion](https://github.com/ray-project/ray/pull/68775#issuecomment-7380796208)

## 3. What happens after a user fixes the first warning?

A cloud configuration can contain several EFS volumes with missing or disabled transit encryption. I checked how often one correction would be enough. Each format covered 128 synthetic six-volume tasks, with every possible set of failing positions represented twice.

| Tasks still failing | Terraform | CloudFormation |
| --- | ---: | ---: |
| Before corrections | 126 of 128 | 126 of 128 |
| Only the first reported volume corrected | 114 of 128 | 114 of 128 |
| All independently identified violations corrected | 0 of 128 | 0 of 128 |

**Only 12 of the 126 failing tasks cleared after the first correction in each format.** This is a deliberately balanced test set. It gives no estimate of the frequency in customer environments.

All 768 Checkov CLI verdicts matched the expected result across the three stages. I used Checkov 3.4.16 with the relevant rule files matching [#8042](https://github.com/bridgecrewio/checkov/pull/8042) and [#8037](https://github.com/bridgecrewio/checkov/pull/8037). I proposed a regression check for listing every affected volume while counting the failed resource once. The additional paths were identified independently. The proposed reporting feature was outside the test.

[My rescan results on Checkov #8071](https://github.com/bridgecrewio/checkov/issues/8071#issuecomment-8293778485) · [Earlier AWS verification](AWS-Order-QA.md)

## 4. Does the filter select the intended rows?

In DuckDB v2.0.1, a folder key and the generated row number shared the name `file_row_number`. I tested three capitalisations, two partition detection modes and two target positions. With the ambiguous inputs, all 12 queries ran and returned different records from the intended row-number selection.

| Row wanted within each file in one region | Expected rows | Returned rows |
| --- | ---: | ---: |
| 1 | 6 | 2,054 |
| 2,048 | 3 | 0 |

Disabling partition detection alone also removed the region information. A separate file-to-region lookup with a distinct name for the folder value preserved the expected records in **18 of 18 comparisons**. Removing a lookup entry deliberately exposed 2,051 missing rows in each of three controls.

This follow-up used the locally installed release. I did not test the [proposed DuckDB change](https://github.com/duckdb/duckdb/pull/31138).

[Original DuckDB discussion](https://github.com/duckdb/duckdb/issues/30630) · [Earlier workaround tests](Mira-DuckDB.md)

---

**My role** — I directed these investigations using KD BulletTrace. OpenAI Codex assisted with research, test implementation, execution and writing. All examples used synthetic data. The upstream changes belong to their respective authors.

[Back to my portfolio](README.md)
