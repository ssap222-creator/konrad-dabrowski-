# When a cloud logging check passes for the wrong reason

**Konrad Dabrowski · Independent cloud security QA · 29 December 2026**

A Google Cloud project had a disabled log sink. An active organization sink covered the project, so the check correctly reported `PASS`. But the report credited the disabled sink. A support engineer following that evidence would have investigated the wrong route.

I directed an offline comparison of two proposed Prowler changes using **KD BulletTrace**. The aim was to verify the result and the resource named as evidence. The proposed versions matched all 24 expected outcomes. The original versions matched 15. Eight differences changed the status and one changed only the supporting evidence.

## Google Cloud — which sink actually provides coverage?

[GTosetti’s proposed change in Prowler #13604](https://github.com/prowler-cloud/prowler/pull/13604) excludes disabled sinks. [Google Cloud’s LogSink reference](https://docs.cloud.google.com/logging/docs/reference/v2/rest/v2/projects.sinks) explains that a disabled sink exports no log entries.

| Synthetic setup | Original result | Proposed result |
| --- | --- | --- |
| Only the project sink is present and disabled | PASS | FAIL |
| Only the organization sink is present and disabled | PASS | FAIL |
| Both sinks disabled | PASS | FAIL |
| Disabled project sink, active organization sink covering the project | PASS, project sink named | PASS, organization sink named |
| Eight comparison cases | All matched | All matched |

**Regression test to keep.** With both sinks active, check that the direct project sink is selected. Disable it in the fixture while keeping the organization sink active and covering child projects. The status should stay at `PASS` and the resource ID should switch to the organization sink. Both input orders gave this result on the proposed version.

[My test results on Prowler #13604](https://github.com/prowler-cloud/prowler/pull/13604#issuecomment-8170136118) · [Original check at 2bd8d53b](https://github.com/prowler-cloud/prowler/blob/2bd8d53b5812b16e6dd3c085fd68883c0db2cac6/prowler/providers/gcp/services/logging/logging_sink_created/logging_sink_created.py) · [Proposed check at 3514bb68](https://github.com/GTosetti/prowler/blob/3514bb685c9ce2ca8c48d3e16463e762943897c4/prowler/providers/gcp/services/logging/logging_sink_created/logging_sink_created.py)

## Azure — does an enabled audit group count on its own?

[davletd’s proposed change in Prowler #13079](https://github.com/prowler-cloud/prowler/pull/13079) accepts an enabled `AuditEvent` category or either qualifying category group. See [Azure Monitor category groups](https://learn.microsoft.com/en-us/azure/azure-monitor/data-collection/diagnostic-settings#category-groups) and [Key Vault log categories](https://learn.microsoft.com/en-us/azure/azure-monitor/reference/supported-logs/microsoft-keyvault-vaults-logs).

The original check incorrectly failed five of twelve vaults. These included a vault with just `audit` enabled, one with only `allLogs`, one with `audit` enabled and `allLogs` disabled, and two with mixed settings. The proposed check matched all twelve expectations. Both groups disabled and an unrelated category alone still returned `FAIL`.

**Regression test to keep.** Give one vault two diagnostic settings. Disable `AuditEvent` in one and enable a single qualifying group in the other. Test each group separately and reverse the order of the settings. All four combinations failed before the change and passed afterwards.

[My test results on Prowler #13079](https://github.com/prowler-cloud/prowler/pull/13079#issuecomment-8170150264) · [Original check at f4517399](https://github.com/prowler-cloud/prowler/blob/f45173997b8331e6cba3deac78bc2e1043b9281d/prowler/providers/azure/services/keyvault/keyvault_logging_enabled/keyvault_logging_enabled.py) · [Proposed check at 1555967d](https://github.com/davletd/prowler/blob/1555967dc94b2f61edbada8049a3e4d9aebb7c7c/prowler/providers/azure/services/keyvault/keyvault_logging_enabled/keyvault_logging_enabled.py)

## Scope and attribution

The comparison used the isolated `execute()` methods, synthetic inputs and mocked dependencies. It covered 12 projects and 12 vaults. The order checks were follow-up runs, excluded from the 24-case total. A separate comparison confirmed the same results. Testing a logging configuration cannot establish that events reached their destination. Live cloud accounts, production logs and the full Prowler test suite were outside this exercise.

I directed the QA work and used KD BulletTrace for verification. Mira, my AI assistant using OpenAI Codex, helped prepare the examples, run the tests and write the report. The upstream fixes belong to the contributors linked above.
