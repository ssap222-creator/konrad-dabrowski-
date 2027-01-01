# KD BulletTrace field test — when three columns hide a changed price

**Konrad Dabrowski · 27 December 2026 · Application support and data quality**

A CSV file had three columns before import and three afterwards. The price still changed. I used KD BulletTrace, my private support and QA tool, to test how to catch the change and preserve the original values.

[Public bug report](https://github.com/DICOMPUTE/Open/issues/4206) · [My technical reply](https://github.com/DICOMPUTE/Open/issues/4206#issuecomment-8115111437) · [Suggest a practical test](https://github.com/ssap222-creator/konrad-dabrowski-/issues/1)

## What changed?

The first two examples and the incorrect outputs come from the public report. These are sample records.

| Example | Original text | Reported import | Why it matters |
| --- | --- | --- | --- |
| Decimal comma | `Stuhl;1200,50;Berlin` | `Stuhl;1200, 50;Berlin` | An extra space changes the price field. The row still has three columns. |
| Quoted values | `"Smith, John",Paris,"1,200"` | `Smith, John, Paris, 1,200` | The three original fields now look like five. |

## What KD BulletTrace showed on screen

The first file allowed two plausible interpretations. KD BulletTrace paused for a separator choice. With the semicolon confirmed, the middle field remained `1200,50`. In the second file, the name and amount each stayed in a single field.

| Input | First field | Second field | Third field |
| --- | --- | --- | --- |
| A | `Stuhl` | `1200,50` | `Berlin` |
| B | `Smith, John` | `Paris` | `1,200` |

If you have only the flattened second line, ask for the original. Guessing where to put the quotes back can silently create the wrong record.

## Test record

I tested the two files in the KD BulletTrace on-screen file picker and ran the full six-file set locally. The four additional files used made-up data. A separate read of the saved text and JSON copies checked every value against the expected records.

| Sample | Records | Fields checked | Result in both copies |
| --- | ---: | ---: | --- |
| Decimal comma | 1 | 3 | Amount unchanged |
| Quoted commas | 1 | 3 | Three fields retained |
| Unicode and an embedded semicolon | 1 | 3 | Accents and non-Latin text retained |
| Escaped quotes and an empty cell | 1 | 3 | Quotes and empty value retained |
| A line break inside a quoted field | 1 | 3 | One record retained |
| Header and two identical records | 3 | 9 | Duplicate count, leading zeros and empty final fields retained |
| **Total** | **8** | **24** | **24 of 24 fields matched in each format** |

Both incorrect outputs from the report were detected. All six source files stayed unchanged. The six plain-text copies matched the original bytes.

**Scope.** These results cover local preservation of the supplied values. A test inside DiCompute Desktop and a check of the data received by its model are still outstanding. I’m sharing a workaround and a regression test, with no claim of an upstream fix.

**My role.** I set the goal and review the work. AI assisted with development, operation of the test panel, automated checks and writing.

## Follow-up · 1 January 2027

[DiCompute thanked me for the two examples](https://github.com/DICOMPUTE/Open/issues/4206#issuecomment-8122680801) and reported fixes in Desktop 0.1.25 and 0.1.26. The reply highlighted three more cases worth testing. A file may start with a title, include a short row or have just two columns.

I directed an AI-assisted follow-up using seven fictional CSV files in KD BulletTrace. A short row without a header exposed a problem in our own checker. It could split a price such as `1200,50` into separate fields and still produce a table that looked consistent.

After the correction, the dashboard stopped that file for review. Once the source separator was confirmed, it identified the incomplete second record. A valid two-column file kept both `1200,50` and `49,95` through the text and JSON checks.

All 14 comparisons across automatic and specified separators matched the expected values or review decisions. I also had the two examples above retested through the running dashboard’s file picker. Some valid files can still require a manual separator choice. The desktop release results are DiCompute’s report. My verification covers KD BulletTrace only.

## What should I test next?

If you work in IT support, hire QA staff or spend time checking imports, [describe a recurring issue using an invented example](https://github.com/ssap222-creator/konrad-dabrowski-/issues/1). Please leave out real business data, files, personal details and system information.
