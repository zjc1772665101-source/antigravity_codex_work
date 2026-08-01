---
name: multi-agent-workflow-example
description: Use a bounded multi-agent workflow when the user requests delegation or the task has independent, risky, or uncertain workstreams.
---

# Example: multi-agent-workflow skill

## Purpose

Use this workflow when the user requests a multi-agent strategy or when a task has independent workstreams, elevated risk or substantial uncertainty.

## Routing example

1. **Explore**: use Luna low/medium to inspect sources, constraints and affected files.
2. **Execute**: use Luna high/xhigh/max for bounded implementation work with exclusive file ownership.
3. **Review**: the primary agent performs final diff, safety and scope review; an independent reviewer is optional rather than mandatory.

Every spawn must explicitly set both `model` and `reasoning_effort`; this applies recursively when a child delegates. Explore requests Luna `low`/`medium` (prefer `low`); Execute requests Luna `high`/`xhigh`/`max` (prefer `xhigh` for complex work). Report `requested`, `accepted`, and `effective` separately; write `effective: not exposed` when runtime attestation is unavailable.

## Invariants

- State the file ownership of each execution agent.
- Do not let two agents write the same file at the same time.
- Preserve user changes and unrelated projects.
- Report observed facts separately from inferences and decisions.
- Do not treat role names, templates, inheritance, task IDs, or successful creation as proof of effective runtime routing.

## Runtime design constraints

An implementation may choose `max_depth = 2` and `max_threads = 20` as conservative design constraints for a particular run. These are examples, not a published copy of any private runtime configuration.
