# Source-only merge-conflict observer adoption

## Scope and source

This caller applies to `edithatogo/claude-scientific-skills` on `main`, starting from
commit `7f87bafa276a82b400accb649c45798095881f8d` and tree `774d8bd3e18abb08ff368895bbf0aaa523fba160`. It belongs to the
repositories-with-open-PRs cohort; no assertion that every current PR is
conflict-free is made.

This maintenance caller applies only to this scientific-skills fork. Skill instructions, scientific examples, adapter manifests, marketplace versions, supporting scripts and upstream attribution retain their existing scope. No scientific task, skill installation/synchronization, model execution, service call or research dataset acquisition is performed. The root agents manifest was read; its scientific-task workflow and local distribution command are not invoked for this GitHub maintenance change.

Both central references select
`edithatogo/repository-standards@815472862ddc38564816363f1d7d98a9a83306dd`. The reusable workflow
has Git blob `8f05c4e0f48445c1c45da0027a9f3541a2dd49f2`. The caller grants
only `contents: read` and `pull-requests: read`, with no local checkout, steps
or inherited secrets. The shared job checks out its fixed central source
without persisted credentials, reads current metadata and may acquire bounded
public Git objects to prepare at most two isolated proposals within 12 minutes.
Repository writes, PR publication, merging, model execution and automatic
consumer acceptance remain outside that authority.

PR changes, default-branch pushes, eligible workflow wake-ups, daily checks and
manual invocation request reconciliation. The three reconciliation workflow
names are excluded from self-triggering. Serial GitHub concurrency may coalesce
pending events and does not promise a separate run for every event.

## Ownership and source validation

Complete current open-PR file inventories were checked: #4 (`ca8a4827dc2b`). None of the prepared
paths overlaps them. Existing workflows, native source, settings, required checks
and scientific or data controls are preserved.

Preparation used only exact root/GitHub/workflow tree metadata and the small
applicable text files. Native Git independently reconstructed every changed
ancestor's original tree identity before creating the scoped maintenance tree.
Unchanged subtree and blob identities are retained without acquiring their
payloads. This is a bounded source view, not a complete working checkout.

The caller passed actionlint 1.7.12 and offline/pedantic Zizmor 1.31.1. Exact
canonical-source/caller checks retain the same 16 rejected source, permission,
execution, checkout, timeout and event-boundary negative controls. The
prepared files passed the existing pinned Gitleaks 8.30.1 staged scanner in a
disposable source view, using the unchanged shared configuration. Repository
ignore files and inline allowances cannot waive that check. This does not
claim full-history privacy or native application-suite qualification.

The README contribution guidance calls for testing changed skills/examples and documenting capabilities. No skill, example or generated adapter changes here; the unique adoption note documents the caller. The release workflow only selects marketplace-version changes or explicit dispatch and was not invoked. Existing privacy checks and applicable proposed-head requirements remain required; no scientific-skill evaluation or full-history scan is claimed.

## Integration and rollback

- [x] Prepare the scoped source change and exact tree/file evidence.
- [ ] Recheck the latest default head and active PR paths before publication.
- [ ] Pass applicable checks and integrate through the normal repository process.
- [ ] Observe a receiving-default-branch run before reporting deployment complete.

Rollback removes this caller. No upstream contribution, local-computer
installation, runtime migration, data release or additional authority is implied.

## Applicable source context

- [README.md](https://github.com/edithatogo/claude-scientific-skills/blob/7f87bafa276a82b400accb649c45798095881f8d/README.md)
- [.github/pull_request_template.md](https://github.com/edithatogo/claude-scientific-skills/blob/7f87bafa276a82b400accb649c45798095881f8d/.github/pull_request_template.md)
- [.github/workflows/release.yml](https://github.com/edithatogo/claude-scientific-skills/blob/7f87bafa276a82b400accb649c45798095881f8d/.github/workflows/release.yml)
- [.github/workflows/privacy-secrets.yml](https://github.com/edithatogo/claude-scientific-skills/blob/7f87bafa276a82b400accb649c45798095881f8d/.github/workflows/privacy-secrets.yml)
- [AGENTS.md](https://github.com/edithatogo/claude-scientific-skills/blob/7f87bafa276a82b400accb649c45798095881f8d/AGENTS.md)
