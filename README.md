# Konrad Dabrowski

**Application support, manual QA and data quality**

I test the steps a user takes, record where they fail and check whether a proposed change preserves the result the user needs. I work in English and Polish. My background includes seven years in technical print production and supervision, where I investigated mechanical faults and print defects while the line was running.

## KD BulletTrace in practice

[**Six rows in, six rows out. Which records changed?**](QA-Rescans-and-Data-Integrity.md)

Two tickets traded labels. Every total still matched. In a bilingual CSV exercise, all 12 altered exports were flagged and all four valid controls passed. I also documented [how two distinct IDs collapsed in Ray](https://github.com/ray-project/ray/pull/68775#issuecomment-8293805062), [what remained after the first Checkov correction](https://github.com/bridgecrewio/checkov/issues/8071#issuecomment-8293778485) and a DuckDB filter that selected the wrong rows. I directed these synthetic tests with AI assistance.

[**When the order of AWS resources changes a security report**](AWS-Order-QA.md)

I tested three proposed changes with KD BulletTrace and assistance from Mira (OpenAI Codex). Two Checkov checks passed a task when an encrypted volume came first and a later volume lacked transit encryption. In Cloud Custodian, changing the order of four VPC connections changed which ones appeared in the report. The proposed versions matched all 85 volume scenarios in each format and all 48 peering batches. The case study links to my three public QA comments and the synthetic results.

[**When a cloud logging check passes for the wrong reason**](Cloud-Logging-QA.md)

I directed independent testing of two proposed Prowler changes for Google Cloud and Azure Key Vault. The original checks matched 15 of 24 synthetic cases. The proposed versions matched all 24. In one case the result stayed at PASS, but the report finally named the active log sink. I used KD BulletTrace for verification, with assistance from Mira (OpenAI Codex).

[**Two rows expected. Two returned. One was wrong.**](Mira-DuckDB.md)

In a local DuckDB investigation, three filters returned the expected number of rows but selected incorrect records. Separating the row index from the folder key preserved the expected results across 63 checks with synthetic data.

[**What happens when the price changes but the column count stays the same?**](Mira-CSV.md)

I used KD BulletTrace to check two reported CSV errors and four additional test cases. The checks detected both errors. All 24 expected fields matched in each output format. The case study shows the original examples, the results and the limits of the test.

**For users, employers and support teams.** [What recurring problem should I test next?](https://github.com/ssap222-creator/konrad-dabrowski-/issues/1) Please describe the expected result using an invented example. Leave out personal information, internal details, files and credentials.

## Selected public work

| Project | What I checked | Evidence |
| --- | --- | --- |
| Ray Data | I directed independent AI-assisted regression tests on Windows and found that the Parquet import error also affected text reads. With the patch, Parquet reads matching the expected data rose from 5/12 to 12/12. All 48 reads across four formats returned the expected data, including Unicode and duplicate counts. Both versions logged Windows access violations, so the result covers data accuracy only. The patch author cited my report before approval and merge on 27 December 2026. | [Test report](https://github.com/ray-project/ray/pull/69031#issuecomment-7928371983) · [Author’s citation](https://github.com/ray-project/ray/pull/69031#issuecomment-8125954445) · [Approval](https://github.com/ray-project/ray/pull/69031#pullrequestreview-6523942243) · [Merged PR #69031](https://github.com/ray-project/ray/pull/69031) |
| LlamaIndex | Eight valid JSON and JSONL samples included Polish, Chinese and an invisible character inside a value. The original core reader accepted two directly and all eight after conversion to separate UTF-8 copies. Two malformed samples still failed. The checks isolated the reader methods. | [Encoding workaround and test scope](https://github.com/run-llama/llama_index/issues/24879#issuecomment-7927773132) |
| Kubernetes website | In another contributor’s deployment preview, four previously broken blog links and four documentation links reached the intended headings. Separately, I reported three course links returning 404 and verified two replacements. | [Preview review](https://github.com/kubernetes/website/pull/59254#pullrequestreview-6299359648) and [training page report](https://github.com/kubernetes/website/issues/62000#issuecomment-7927929589) |
| Prometheus | I submitted a Docker example for the TLS guide. In an Ubuntu lab, the HTTPS readiness check returned 200, the client rejected a hostname mismatch and plain HTTP returned 400. | [Pull request #3223](https://github.com/prometheus/docs/pull/3223) and [test results](https://github.com/prometheus/docs/issues/2290#issuecomment-7619354129) |
| pptxtoimages | A command failed after installation. After a local correction, three slides with Polish text, shapes and colour converted in order on all three Windows runs. The reporter’s Linux Mint environment remains unverified. | [Troubleshooting reply](https://github.com/brkcvlk/pptxtoimages/issues/2#issuecomment-7865587933) |
| Docker on Linux | I compared DNS lookups on an Ubuntu host and in a container using the reported Docker Engine version. Both succeeded. I documented the environmental differences and the limits of that result. | [Comparison report](https://github.com/docker/desktop-linux/issues/307#issuecomment-7530574616) |

## EVEC volunteer work in website testing and design

At the EVEC Volunteers Academy, I tested the Volunteer.org.gr homepage and five articles on a phone and laptop. I documented confusing registration routes, language changes and inconsistent age guidance in a report with six screenshots. I revised the scope after feedback from the coordinator. The Academy approved two separate submissions covering the first days of onboarding and use of its social media screen on a phone.

**Would a first-time visitor know what the volunteer actually does?** On the Volunteer Voices section of the homepage, one photo gave no clue about the activity. I suggested showing the work itself in an agreed photo without identifiable faces. EVEC approved the recommendation on 27 December 2026.

EVEC also selected my cover *Kindness is in your hands* for the article *Small Acts of Kindness: Real Ways to Help in Greece* and approved my social post *A chat with a neighbour. Give an hour.* for publication. I directed and reviewed the Canva layouts with AI assistance, checked image credits and used a real photograph for the cover and public-domain museum artwork for the post.

## Independent projects and lab work

- **Data integrity.** In local tests of [DuckDB CSV handling](https://github.com/duckdb/duckdb/issues/30572), one reading mode returned no rows for ten files with Windows line endings. Strict SQL reads preserved the expected values across all 20 files. [Separate quoting checks](https://github.com/duckdb/duckdb/issues/30573) and a [pandas JSON exercise](https://github.com/pandas-dev/pandas/issues/73219) showed how row counts can stay correct even when values change.
- **KD BulletTrace and support tools.** I directed the development of tools for tracking cases, recording test evidence and preparing handovers. A pilot grouped 34 training and pilot records into 27 cases. I practised pausing, resuming and escalating a simulated outage.
- **Cloud and Linux.** I restored SSH access from Windows to an Ubuntu lab and confirmed the remote account. Read-only Google Cloud checks distinguished a billing requirement from a disabled API in two similarly named projects.
- **Integration and security.** I tested a corrected sample purchase order through JSON conversion and a local API. In a separate simulated phishing case, I documented what the email and sign-in records established and what still needed checking.
- **Monitoring and recovery.** Personal projects include checking for gaps in time-series data, comparing forecasts with recorded results and verifying encrypted backup copies. Market exercises use simulated transactions.

## My role

I set priorities, define what a successful result should look like and review findings. I use AI, including ChatGPT and Codex, for research, implementation, automated tests and editing. I carry out hands-on checks such as the mobile website review and guided SSH retest. The linked contributions describe my role in each case.

## Training

[Google Cybersecurity Professional Certificate](https://www.coursera.org/verify/professional-cert/E3UBLKRCQW7L) and [Programming for Everybody, University of Michigan](https://www.coursera.org/verify/2UC31A3BMWPM).
