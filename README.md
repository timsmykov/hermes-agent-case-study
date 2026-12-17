# Hermes Agent: A Self-Hosted Workspace on a Linux VPS

**Tim Smykov · Systems integration · December 2026**

I deployed [Hermes Agent](https://github.com/NousResearch/hermes-agent) on a Linux VPS and configured three profiles for personal reports, study coordination and infrastructure checks. I connected Desktop and Telegram to the gateway and enabled eight recurring jobs across the three profiles.

One workflow illustrates how the pieces fit together. A scheduled storage check writes a report to the Hermes Inbox. A separate service archives the completed report in Gbrain. If that service retries, I want one searchable copy in Gbrain and the original still available in Hermes.

## What runs where

```mermaid
flowchart TB
  D[Desktop] --> G[Hermes gateway]
  T[Telegram] --> G
  G --> P[Personal workspace]
  R[Scheduled work] --> P
  R --> S[Study coordinator]
  R --> I[Infrastructure checks]
  P --> K[Kanban and Inbox]
  S --> K
  I --> K
  P --> M[Scoped MCP tools]
  S --> M
  M --> B[Browser adapter]
  M --> N[Gbrain knowledge base]
  M --> W[Workspace documents]
  B --> C[Managed browser]
  K -. selected reports .-> N
```

This is a logical view of the paths used in the case. The profiles share a host. They organize work and tool access, but they are not independent security sandboxes.

## Deployment decisions

### 1. Test browser access with a fresh client

Chrome runs independently of the Hermes gateway. An existing connection can stay healthy even when a new client cannot load the library it needs. I configured a shared runtime for the browser library and its transport, then tested the loader and remote client with the fallback path unavailable.

The same distinction mattered for document access. I checked that a tool could retrieve a known record, not just that its name appeared in a list. The [Gbrain case study](https://github.com/timsmykov/gbrain-knowledge-base-case-study) covers retrieval separately.

### 2. Give every recurring job one owner

I assigned each recurring job to one profile and checked for overlapping triggers. I kept completed previews in the archive so they would not count as active work.

| Profile | Enabled schedules |
| --- | ---: |
| Personal | 4 |
| Study | 1 |
| Infrastructure | 3 |

For the storage check, I compared the archived report with the Inbox original, then ran reconciliation again. The contents matched, and the second pass created no duplicate.

### 3. Check what comes back from backup storage

I separated application state from workspace files, encrypted the backup sets and stored them off the VPS. Two verification runs downloaded and decrypted the copies and checked 19 databases in isolation. Starting a second gateway during a test could trigger real work, so the checks stopped before that point.

**What this proves:** the tested copies could be retrieved and inspected. **What it does not prove:** that a fresh host can take over within a particular recovery time.

## A change that went upstream

The deployment also exposed a smaller usability issue: notifications for background work displayed internal process identifiers and raw terminal output. I proposed [a change to the gateway](https://github.com/NousResearch/hermes-agent/pull/54266) to make those messages readable and bound the output. A maintainer incorporated the fix in [merged PR #110332](https://github.com/NousResearch/hermes-agent/pull/110332), preserving authorship. The original PR was not itself merged.

## Scope and evidence

I designed the workspace, configured the profiles and integrations, and directed the deployment and verification with AI-assisted engineering tools. Hermes Agent and Gbrain are existing projects. This repository documents my integration, not the underlying platforms.

[Verification notes](verification.md) describe the checks, the evidence available to a reader and the remaining gaps. Live configuration, personal records and credentials are intentionally excluded.
