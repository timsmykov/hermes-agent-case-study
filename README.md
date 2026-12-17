# Moving a live agent workspace from OpenBot to Hermes

**Tim Smykov · Systems integration · December 2026**

I could stop the old agent container and still break a browser session hours later. The browser was running independently, but the code that opened the next session lived inside the old installation. A successful health check on an existing connection would miss that dependency.

I moved my personal workflows to [Hermes Agent](https://github.com/NousResearch/hermes-agent) on a Linux VPS. The hard part was deciding what should move with the agent, what should survive the next change of agent, and how to prove the difference.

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

## Three decisions that shaped the migration

### 1. Test a new session with the old installation out of reach

I moved the browser library and its transport into a shared runtime and updated the consumers. Before removing the old installation, I made its directory inaccessible to the test processes and exercised the loader and remote client. That test asked a more useful question than “Is Chrome up?”: **Can a new client still connect after the migration?**

The same distinction mattered for document access. I checked that a tool could retrieve a known record, not just that its name appeared in a list. The [Gbrain case study](https://github.com/timsmykov/gbrain-knowledge-base-case-study) covers retrieval separately.

### 2. Give every recurring job one owner

I separated personal reports, study coordination and infrastructure checks. Before handing over scheduled work, I checked the old triggers and paused the overlapping schedules. I kept completed previews out of the active queue and archived their definitions rather than treating every historical entry as a live job.

| Profile | Enabled schedules at cutover |
| --- | ---: |
| Personal | 4 |
| Study | 1 |
| Infrastructure | 3 |

For example, a storage check produces a report in the Hermes Inbox. A separate service picks up eligible completed reports and archives them in Gbrain. I compared the saved report with the original, then ran reconciliation again. The second pass did not create a duplicate. Keeping the Inbox copy meant that I could check the result independently of the archive.

### 3. Check what comes back from backup storage

I separated application state from workspace files, encrypted the backup sets and stored them off the VPS. Two verification runs downloaded and decrypted the copies and checked 19 databases in isolation. Starting a second gateway during a test could trigger real work, so the checks stopped before that point.

**What this proves:** the tested copies could be retrieved and inspected. **What it does not prove:** that a fresh host can take over within a particular recovery time.

## A change that went upstream

The deployment also exposed a smaller usability issue: notifications for background work displayed internal process identifiers and raw terminal output. I proposed [a change to the gateway](https://github.com/NousResearch/hermes-agent/pull/54266) to make those messages readable and bound the output. A maintainer incorporated the fix in [merged PR #110332](https://github.com/NousResearch/hermes-agent/pull/110332), preserving authorship. The original PR was not itself merged.

## Scope and evidence

I chose the migration boundaries, configured the deployment and integrations, and directed the cutover and validation with AI-assisted engineering tools. Hermes, OpenBot and Gbrain are existing projects. This repository documents the integration; it is not a fork or a copy of the running system.

[Verification notes](verification.md) describe the checks, the evidence available to a reader and the remaining gaps. Live configuration, personal records and credentials are intentionally excluded.
