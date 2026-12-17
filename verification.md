# Verifying the Hermes Agent Deployment

[Case study](README.md) · Deployment snapshot, 16–17 December 2026

The public pull requests provide independent evidence for the notification change. The remaining observations come from my private deployment. The checks below explain how to challenge those observations in a comparable setup without publishing logs or personal data.

| Failure to look for | Check | Observation and limit |
| --- | --- | --- |
| A long-lived browser connection hides a missing library | Disable the fallback library path and start a fresh client using the shared adapter. | The loader and remote client both passed the check using the shared runtime. This test covered those consumers, not every process on the host. |
| A running gateway has no usable data source | Search for a known record via the personal MCP connection and read the matching page. | Both operations returned data. Tool discovery alone would not have verified the read path. |
| Overlapping triggers can send the same report twice | Inspect triggers and compare archived and active job definitions by profile and ID. | The archive contained 18 inactive entries alongside the eight enabled ones. The live inventory had eight distinct enabled IDs. Four had a recorded successful last run; the others had no last status at inspection. The inventory is not eight successful executions. |
| A retry archives the same result twice | Compare the final Inbox report with its archived content, then replay reconciliation for the same report. | The storage report matched and the replay created no second copy. This does not establish exactly-once delivery for unrelated channels. |
| An uploaded backup cannot be used | Retrieve the encrypted sets from remote storage, decrypt in isolation, inspect the databases and keep outbound jobs disabled. | Two read-back checks covered 19 databases. A full rebuild on a clean host remains untested. |

## One operational trade-off

A shared runtime gives several clients access to the same browser library, but a broken update can affect all of them. I recorded checksums for the runtime and tested the clients against it. After an upgrade, I would repeat the fresh-session check even if the browser health check passes.

## Public review trail

- [Original proposal by Tim Smykov](https://github.com/NousResearch/hermes-agent/pull/54266)
- [Maintainer’s integrated change and attribution](https://github.com/NousResearch/hermes-agent/pull/110332)
- [Related work: MCP transport and session lifecycle](https://github.com/timsmykov/mcp-lifecycle-case-study)
