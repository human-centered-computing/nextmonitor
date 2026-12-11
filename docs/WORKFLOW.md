# NextMonitor · Independent module operations

[English](WORKFLOW.md) · [Türkçe](WORKFLOW.tr.md) · [Module page](../README.md)

Proposed operator workflow. This repository's main branch currently documents NextMonitor but does not contain a runnable service controller. Observing health is not permission to install, start, stop, or update a module.

![Workflow stages and stop condition](../assets/workflow.en.svg)

## Algorithm

1. **Read the module catalog.** Load stable module ID, installed state, dependency information and approved version reference. Keep installed state separate from health.
2. **Check access and current health.** Require the matching NextRole scope on the service. Distinguish not installed, stopped, running, degraded, and unknown.
3. **Apply a requested lifecycle action.** Validate the exact module, action and dependency impact. Separate install, start, stop and update. Acquire a lock for that module and leave unrelated modules unchanged.
4. **Verify the result.** During transitions show pending status. Declare running only when the intended module's health check passes. If a dependency is unavailable mark the affected capability degraded or blocked.
5. **Record result and recovery path.** Record actor, module, operation, revision and outcome; keep secrets/payloads out of logs. On failure preserve data and offer a reviewed retry or rollback.

## Stop conditions

A health timeout is not proof that a module is stopped or absent. Never install or restart on that signal alone. A stop operation must not delete persistent volumes or silently cascade to other modules.

## Acceptance criteria (proposed checks)

- Without the proper role a lifecycle request is denied and runtime state does not change.
- Stop a fixture module; unrelated module fixtures still respond and its volume survives restart.
- An unknown health status neither starts an installation nor shows a false running badge.

This documentation change does not claim a runtime check or a deployment.

## Sources and scope

- Reviewed `main` commit: `5725c1265b56827265ff1424aee717a2f268f18c`.
- [NextMonitor product scope](../README.md)
- [NextMonitor planning](https://github.com/human-centered-computing/nextroadmap/tree/main/NextMonitor)
- [NextRole](https://github.com/human-centered-computing/nextrole)
