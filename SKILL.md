---
name: security-blueprint
description: Design, review, and verify defensive application security controls in a codebase. Use for authentication, authorization, tenant isolation, sensitive data, secrets, trust boundaries, uploads, webhooks, dependencies, and security-sensitive changes. Identify control gaps from code and configuration, propose scoped remediation, and verify expected allowed and denied behavior with safe local fixtures.
---

# Security Blueprint

Use this skill for secure design, defensive code review, and implementing safeguards within the requested scope. Do not develop exploits, probe live targets, bypass safeguards, or access real secrets. Review-only means no changes. Use synthetic data and trusted local tooling; do not send code, configuration, or findings to external services without approval.

## 1. Locate the boundary and policy

Find applicable project security requirements, architecture notes, entry points, authorization policy, deployment configuration, and tests. Trace a representative request or message from caller through policy enforcement and storage to its effects. Include background workers, bulk actions, caches, exports, and callbacks if they access the same assets. Identify actors, tenant ownership, data sensitivity, and where trust changes. Write the expected rule as actor → action → resource → conditions. Distinguish evidence from assumptions about infrastructure or runtime configuration.

## 2. Choose controls that implement the rule

- **Identity:** use the project’s supported identity integration and vetted cryptographic libraries. Validate intended issuer, audience, integrity, and expiry for applicable credentials. Define session expiration and revocation where required.
- **Access:** deny by default at a trusted boundary. Check action, resource ownership, and tenant context on the server for every path. Derive tenant context from verified identity and membership, not arbitrary request fields. UI visibility, flags, and capability support are not authorization. Where state affects permission, enforce the check and write atomically where feasible.
- **Inputs and effects:** validate types, size and accepted fields; use parameterized database operations and context-appropriate output encoding. Constrain resource usage and outbound destinations where relevant. Fail safely when required validation or policy services are unavailable.
- **Sensitive data:** minimize collection and disclosure, avoid logging secrets or sensitive payloads, and define retention. Keep credentials in approved secret storage with scoped access and a rotation plan. Use redacted placeholders, never credential values, in docs and tests.
- **Dependencies and deployment:** prefer maintained components and existing trusted checks. Review relevant lockfiles, runtime defaults, CI permissions, and permission changes. Separate environments and avoid expanding deployment privileges as a convenience.

Apply only controls relevant to the surface. If a team uses ASVS, map evidence to its selected version and requirements; do not claim compliance from a partial code review.

## 3. Verify and report

Add focused local regression checks for allowed requests, denied requests, boundary values, and failure paths. For access changes, exercise a permitted actor, an actor without the needed permission, and a mismatched tenant when applicable. Assert denied operations produce no state change or confidential response. Use only disposable test state. Do not execute changes against production.

For each finding report the affected path, expected policy, observed control gap, impact and uncertainty, smallest fix, and verification evidence. Distinguish checks run from proposed checks, and surface unresolved policy decisions rather than widening access by assumption. Require explicit approval for production configuration, permission, or credential changes.

**Example:** For an OBS widget’s sales toggle, `supported` describes capability and `enabled` describes state. Authorization is a separate server-side check of the actor’s permission on that widget within the trusted tenant. Verify the allowed transition and that a denied request leaves the setting unchanged.

## Related decisions

Use `api-contract-blueprint` for client-facing error and interface semantics, `configuration-blueprint` for configuration sources and secret references, and `data-model-blueprint` for persistence invariants. None is required to use this skill.

## Documentation and context continuity

Keep documentation current during the work, not in a final cleanup pass. When a change affects behavior, structure, contracts, data, operations, security, or user-visible behavior, update the nearest authoritative project document in the same slice and record the verification result. If no documented claim changed, do not create noise.

Use the project's existing instruction entry point for agent navigation. Prefer one shared root `AGENTS.md` when the project uses it; for Claude Code, respect the existing `CLAUDE.md` and use `@AGENTS.md` only when supported and appropriate; for OpenCode and other clients, follow their documented instruction-file discovery. Do not create duplicate instruction files merely because several clients exist.

In that entry point, maintain a short routing table with concrete links: the exact skill name and URL/path to its `SKILL.md`, the relevant project document path/section, and when to consult it. Link to the actual checked-out file for project-local skills and to a reviewed repository URL or pinned revision for external skills. Links route context; they do not imply that a client will automatically load another skill.

Before handoff or expected context compaction, update the existing issue, plan, PR, or task record with: objective and non-goals; decisions and reasons; exact changed paths; relevant skill/document links; commands and results; unresolved questions; and one concrete next action. Never put secrets, private prompts, or unverified assumptions in these records. On resume, read the project instruction entry point, then the task record and only the linked sources needed for the next action. Confirm important facts against the current files and diff; treat summaries as pointers, not authority.

