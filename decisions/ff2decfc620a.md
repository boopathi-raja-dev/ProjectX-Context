---
schema_version: 2
id: ff2decfc620a
title: Use TanStack Query for server state
type: decision
level: L2
status: proposed
created_at: '2026-12-05T14:35:53.009975Z'
updated_at: '2026-12-05T14:35:53.009975Z'
expires_at: null
projects: []
tags:
- frontend
- data-fetching
- tanstack-query
supersedes: []
superseded_by: null
sensitivity: normal
review:
  required: true
  pr: null
visibility: external
recorded_by:
  client: claude-code
---

Server state must use TanStack Query. Never perform raw fetch calls inside components.