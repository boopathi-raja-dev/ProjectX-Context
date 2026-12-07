---
created_at: '2026-12-05T14:35:53.009975Z'
expires_at: null
id: ff2decfc620a
level: L2
projects: []
recorded_by:
  client: claude-code
review:
  pr: null
  required: true
schema_version: 2
sensitivity: normal
status: expired
superseded_by: null
supersedes: []
tags:
- frontend
- data-fetching
- tanstack-query
title: Use TanStack Query for server state
type: decision
updated_at: '2026-12-07T15:13:27.014476+00:00'
visibility: external
---

Server state must use TanStack Query. Never perform raw fetch calls inside components.