# Maintenance for Garage in the shared Renovate schedule

## Definition

Outcome: Resolve the shared engineering guidance and let the existing schedule process `vhco-pro/terraform-provider-garage`.
Preserved contract: Keep the current scheduler, App, other targets, review-only PR policy and production switches.
Task base: 9fa5fa4ccd6e60e3f03ffd295c4d535b387fc0ca.
Affected paths: AGENTS.md, config/targets.json and this record.
Verification inputs: The runner at the task base, its Bun 1.5.0 toolchain, the target-policy module and the shared engineering docs.
Proposed change: Update the docs pin to 6be2e0614b4d69c778986319dc45a211855e3800, then add Garage to the existing list.
Required checks: Resolve the requested docs from the repository pin with vh-adlc. Confirm the old policy excludes Garage, the new policy includes it once, the workflow lints and all 80 unit checks pass.

## Evidence

vh-adlc knowledge returned `answered` with `source: repository` and the new revision. The baseline target assertion exited 1. The updated assertion passed with one entry. Runner checks passed with Bun 1.5.0. The org app has access to all repositories and the schedule was already enabled.

## Reviews

### R-1

Target: f23bf2fd344e30b9bac24703d95ded466879c2fa
Model: unknown
Isolation: procedural

```text
NO FINDINGS
```

## State

Locally complete. The reviewer reran the 80 checks and workflow lint and verified the known-target policy before and after the change.
