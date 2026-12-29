# When the order of AWS resources changes a security report

**Konrad Dabrowski · Independent cloud security QA · 29 December 2026**

I put a volume with encryption enabled first, a non-EFS volume second and an EFS volume without an encryption setting last. Two original Checkov checks passed the task. Reversing the same three volumes made both checks fail. In both proposed versions the task failed in either order, and the report pointed to the correct volume.

I used **KD BulletTrace** to compare the original and proposed checks. The same question also helped test a different problem in Cloud Custodian. Would moving a VPC peering connection further down a list make it disappear from the report?

| Pull request and my public test notes | What counted as a match | Original | Proposed |
| --- | --- | ---: | ---: |
| [Checkov #8042 · Terraform](https://github.com/bridgecrewio/checkov/pull/8042#issuecomment-8170373828) | Correct decision and first failing volume if applicable | 69/85 | 85/85 |
| [Checkov #8037 · CloudFormation](https://github.com/bridgecrewio/checkov/pull/8037#issuecomment-8170385917) | Same expectations in CloudFormation | 69/85 | 85/85 |
| [Cloud Custodian #11472 · VPC peering](https://github.com/cloud-custodian/cloud-custodian/pull/11472#issuecomment-8170393326) | Entire batch returned the expected connections and owner annotations | 0/48 | 48/48 |

### Which volume should the report name?

For each format I tested every list of zero to three volumes, including repeats. Each position had four possibilities. **N** was a non-EFS volume, **E** had transit encryption enabled, **D** had it disabled and **M** omitted the setting. [AWS documents the disabled default for an omitted setting](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/specify-efs-config.html). The expectation for this rule was to fail at the first D or M, counting positions from zero across the whole list.

| Order | Original in both formats | Proposed in both formats | Reason |
| --- | --- | --- | --- |
| E N M | PASS | FAIL at 2 | The middle volume still occupies a position. |
| M N E | FAIL at 0 | FAIL at 0 | Reversing the list moves the same problem to the front. |
| E D M | PASS | FAIL at 1 | Both later volumes fail. The first one should be named. |
| E N E | PASS | PASS | Both EFS volumes meet the rule. |

Each original method gave 16 false passes. Fourteen occurred on lists of three volumes. Each proposed method named the right volume in all 70 failing cases. The remaining 15 cases passed. The two implementations shared the same 85 scenarios.

[All 85 volume results](AWS-EFS-results.csv) · Terraform [abaf2cee](https://github.com/bridgecrewio/checkov/blob/abaf2cee92b6bd2185ac1a499caca55cf2850847/checkov/terraform/checks/resource/aws/ECSTaskDefinitionEFSVolumeEncryption.py) → [e2563e0d](https://github.com/YASHAS-MN/checkov/blob/e2563e0db73e03edc37d90ea6d7dbccef7c19198/checkov/terraform/checks/resource/aws/ECSTaskDefinitionEFSVolumeEncryption.py) · CloudFormation [7604c6bc](https://github.com/bridgecrewio/checkov/blob/7604c6bca0470f3ec22e4770405d2ca0584ffb02/checkov/cloudformation/checks/resource/aws/ECSTaskDefinitionEFSVolumeEncryption.py) → [3032dd45](https://github.com/YASHAS-MN/checkov/blob/3032dd45f66bec14ae1ff9ac0567a643c5995ac9/checkov/cloudformation/checks/resource/aws/ECSTaskDefinitionEFSVolumeEncryption.py)

### Which connection should disappear when a partner is allowed?

I tested four connections. **L** was local. **W** connected to a partner. **A** and **R** involved the same outside owner, once as accepter and once as requester. I ran all 24 possible orders with the partner allowed, then all 24 without that exception. Only W should change.

| Partner setting | Expected per batch | Original findings across 24 orders | Proposed findings across 24 orders |
| --- | --- | ---: | ---: |
| Allowed | A and R | 12 of 48 | 48 of 48 |
| Outside the allowed set | A, R and W | 18 of 72 | 72 of 72 |

The original method checked only the first connection in each batch. It sometimes returned a correct finding, but never the complete set. The proposed method reported A and R separately and identified the correct owner on each. The 120 expected findings count repeated observations of four synthetic connections.

[All 48 batch results](AWS-Peering-results.csv) · [Filter reference](https://cloudcustodian.io/docs/aws/resources/peering-connection.html#cross-account) · Cloud Custodian [fbcad7bb](https://github.com/cloud-custodian/cloud-custodian/blob/fbcad7bb54e85243bdf429f58a8843a46e159944/c7n/resources/vpc.py) → [9979eec5](https://github.com/ericdahl/cloud-custodian/blob/9979eec5e3df045bc4c4d3d27d544ffbb7a055be/c7n/resources/vpc.py)

### Scope and credit

I directed independent offline tests of changes by YASHAS-MN in Checkov and ericdahl in Cloud Custodian. Mira (OpenAI Codex) assisted with testing and writing. The contributions linked above are QA comments and regression suggestions. The pull request authors wrote the changes.

We tested the isolated Python methods with synthetic dictionaries, stand-ins for Checkov result constants, JMESPath 1.0.1 and a fixed set of allowed accounts. A separate calculation checked all decisions, failure paths and owner annotations. These tests covered neither infrastructure parsing nor live AWS resources. We did not run the full project suites.
