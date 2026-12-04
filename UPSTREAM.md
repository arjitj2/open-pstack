# Upstream synchronization

Arjit Jaiswal maintains this distribution directly against [Cursor's Pstack](https://github.com/cursor/plugins/tree/main/pstack). [Eric Litman's Open Pstack](https://github.com/ericlitman/open-pstack) is the historical basis of this port and remains an advisory source of fixes. Its releases do not control this distribution's updates.

This page records the current Cursor baseline and the maintainer procedure for reviewing, adopting, and releasing upstream changes.

## Current sync point

| Source | Value |
| --- | --- |
| Repository | `https://github.com/cursor/plugins.git` |
| Path | `pstack/` |
| Commit | `aa9d1dfec8a1e0a24e6cd71fb4f85d8ce66e75cb` |
| Upstream version | `0.15.51` |
| open-pstack version | `1.18.6` |

The table records the packaged version on `main` and the Cursor content it incorporates, minus the exclusions below. Detecting or reviewing a newer Cursor commit does not advance this baseline. Cursor's version identifies the imported content. The open-pstack version identifies the cross-harness package, and its numbers are independent of Cursor and Eric's port.

The upstream README at this baseline is [cursor/plugins `pstack/README.md` @ aa9d1dfe](https://github.com/cursor/plugins/blob/aa9d1dfec8a1e0a24e6cd71fb4f85d8ce66e75cb/pstack/README.md). [CHANGELOG.md](CHANGELOG.md) records the baseline of each release, and [NOTICE.md](NOTICE.md) records provenance.

## Upstream-only exclusions

- The `aa9d1dfe` adaptation adds manual No Prose, controlled Eval guidance and shared Help recipes. Mandatory permissions, spending, routing and ownership policy stays outside prose ablation. Project paths, registered host names and exact session-specific observable evidence replace Cursor assumptions. Saved Arena descriptors, efforts and recovery remain; the raw helper-model selector is excluded. README additions stay external and unapproved; Cursor guide and literal versions stay upstream. [PR #204](https://github.com/arjitj2/open-pstack/pull/204) records bounded native effects, supplied-data limits and the initial read-only Git scope failure.

- The `4d5593ed` and `eb55343a` adaptation adds optional Lean proof charts and keeps existing TLA+ commands. Shared host invocation, callable formal handoff and explicit Java/TLC overrides remain. Lean uses the version-specific extractor and checksum-pinned compiler. Chart sizes are budgets; finding paths and marked proof structure can exceed them. Custom branch/detail views can replace default tactic text. README additions stay unapplied pending owner approval; Cursor guide and literal versions stay upstream.

- The `2dd5c0cc` and `9e278fe4` Reframe changes retain manual invocation in both hosts, checked source links, raw-file grounding and ambiguity-first terminology. The shared help entry points to Reframe. Codex receives manual-only metadata, and the skill uses registered host invocation names. README additions remain unapproved outside the repository; Cursor guide and literal version changes stay upstream. Provider defaults and public interfaces remain.

- The `0b46ec39` adaptation imports Statechart CRLF parsing and shell-independent process cleanup. Both hosts retain their invocation names and tool overrides. The Gemini model defaults and automatic saved-model and effort migrations from `e58dd043` and `dd24b670` remain excluded. Provider-qualified choices and independent numbering remain. Native Windows execution is not verified by the macOS host tests.

- The `2f87c854` adaptation keeps shared worker briefs, shorter architecture, principle and writing guidance, and durable Reflect filtering. The full Architect Arena and three native Reflect reviewers plus synthesizer remain. Saved roles, efforts, recovery and spending limits remain. Parent dispatch, Git ownership, public CLI and review gates remain. Raw Opus-first defaults, speed and effort caps, worker authority overrides, mandatory ready PRs, workflow removals, generated adapters and README content remain excluded.

- The `bf0c7cd8` catch-up condenses How and Why into shared instructions while preserving configured explorer/explainer and native evidence roles. Direct tracing replaces mandatory How handoffs in the changed grounding steps. Arena prefers a known different model vendor within the saved pool and records actual descriptors after recovery. Cursor default-family, effort, speed, assignment-migration and role-removal changes remain excluded. Cursor guide, generated adapter, Benny, README and literal version edits stay upstream. Statechart parent-entry routing and SANY line/column diagnostics are retained with the existing port type and macOS process-test adaptations.

- Commits `799151d` and `6fecddb` add and relocate `make-bot-ui`. It depends on Cursor routines, webhook events, and UI primitives that Claude Code and Codex do not share.
- Four `disable-model-invocation: true` lines from `73f8be4` are not applied to `how`, `why`, `unslop`, or `typescript-best-practices`. Poteto-mode invokes those skills by name, and the flag blocks that route on Claude Code.
- The `23a56e2` default-model hunks for `bug-fix`, `perf-issue`, and `hillclimb` are not applied, and the equivalent hunks in `889ec4b` and `70b2dc8` carry the same exclusion. The first-run defaults for those roles stay on `codex:gpt-5.6-sol@max` for cost. Existing user assignments take precedence.
- The `23e4138` invocation flags for `benchmark-checklist` and the numerical-evidence principle are adapted to preserve automatic workflow use. The new `correct` skill keeps its manual invocation flag. Cursor-only guide content remains excluded.
- The `9511e60` test-deletion instruction preserves meaningful absence and relational-contract tests, matching this port’s test-behavior principle.
- The `4e5b1cf` help workflow uses this distribution’s owning documents, namespaced invocation, native/external routes, and host startup controls. Cursor Custom Modes, excluded `make-bot-ui`, and Cursor-only guide edits are not applied.
- The `2cbf585` guide-only refresh stays upstream; this distribution links Lauren's guide and keeps portable prompting guidance in `poteto-help`.
- The `df58112` model and effort changes are excluded. This distribution retains Sol as a first-run family, its existing provider-qualified panel and role defaults, and confirmed budget ceilings that do not raise lower saved efforts. Cursor's model availability and two-model panel do not define access in Codex or Claude Code. Its accompanying panel-count prose, test fixture rename, and guide edits stay with that excluded model change; neutral help wording is retained.
- The `e5a02f8` Agent Plugins v1 root manifest is deferred until its new-format discovery is validated. Existing tested Codex and Claude manifests remain the supported package entry points; this is not a claim that either host is incompatible with the additional format.
- The `b93e811` fallback search through Cursor plugin caches is replaced by the parent supplying its active installed skill path and bundled sibling-leaf paths. Choosing the highest cached version could select an unverified candidate. Cursor-only menu wording and already-absent ignored frontmatter need no separate portable mechanism.
- Cursor version-only changes retain this distribution's independent release numbering. `ketchup` keeps current-chat anchoring, read-only status checks, explicit UI authorization and evidence/proposal distinctions while adopting the short small-visual format. Goal restatement is manual-only in both hosts.
- The Claude manifest does not take the logo field from `efa2a53` because Claude Code has no schema for it. The Codex manifest exposes the shared asset instead.
- The `ce649c0` job-specific effort, speed and nearest-family substitutions remain excluded under the saved descriptor and recovery policy. GitHub frontier discovery replaces Graphite, records the canonical GitHub checkout identity or an explicit base-repository override and rejects unsupported fork ancestry before writing. Untested Origin CLI mappings are excluded. Shipping and autopilot retain the port’s expected-head, queue-disarm, captured-lease and no-implicit-deadline rules.
- The `8043881` automatic catch-up uses Ketchup’s response format without implicitly invoking its manual read-only workflow. The `79afd75` Sharpen skill preserves manual invocation in both hosts and explicit user constraints.
- The `afd51cf6` Ketchup update retains human-message anchoring, read-only scope, explicit UI authorization and grounded proposal labels. It uses available chart tools rather than Cursor’s `/visualize`, makes table counting explicit, and keeps action consequences together while requiring a visual for unpictured choices.

- The `182f2ce` generated Claude tree is not imported. This distribution keeps one shared Codex/Claude package and its existing adapters. Upstream's session-model substitution, setup shutdown, newest-transcript selection and manual-skill workaround conflict with preserved routing and evidence rules. Its portable question-tool mapping corrects the remaining `AskQuestion` name in setup. The upstream README and adapter remain source references.

The `a968159` skill-name corrections already match this distribution. Its naming check runs in the existing static metadata checks instead of an upstream tree generator. The `1b80080` alternate Claude model-rule location and implicit model inheritance remain excluded. This port keeps its established sheet storage, exact routes, local skill references and forge/worktree mappings. The generated README/guide copies and blanket skip placeholders are not imported; unavailable critical pickup context must not become fabricated completion evidence. README changes require owner approval and were not part of this catch-up.

The `019a6a2` README and Cursor-guide refresh remains upstream. Its docs-vs-tree checker assumes Cursor paths, complete README inventories, built-ins and model defaults. This distribution keeps its owning-document inventory, link/anchor checks and provider-ID checks. No README edits were approved or made, and no packaged skill, agent or manifest changed. This excluded commit advances the review ledger without changing the incorporated package baseline.

The `16541c6` and `bc14437` Ketchup changes list every waiting item without a word-count cutoff. They supersede the earlier per-item waiting-cost and mandatory-visual format while preserving human-message anchoring, read-only scope, UI authorization and evidence limits. The `75fabac` Sharpen change removes its rewritten-prompt ban; manual invocation, task execution and explicit user constraints remain.

The `4382e68`, `6b78e9f` and `7b353f7` formal-verification skills use the active host’s project-skill location and parent-owned Git operations. Native registration, bounded real-code execution, disposable fault sensitivity and verification-only maintenance remain required. The `f9be7aa` setup offers require successful smoke and an explicit yes; existing matching harnesses suppress duplicate offers. Help links the shared skills. Cursor-specific version, README and guide copies through `d457567` stay upstream.

The `disable-model-invocation: true` flags from `4382e68` and `7b353f7` are not applied to `create-formal-verification-skill` or `maintain-formal-verification-skill`. Both remain model-invocable for parent verification workflows, matching the existing regular verification pair. In particular, Setup must invoke formal creation after successful smoke and explicit consent; the upstream flag blocks that model-origin Skill call in Claude Code. Automatic selection in either host remains unverified.

The changes from `88d4751` through `ab1f702` use the final typed Statechart compiler, not its superseded JavaScript APIs, PNG renderer or intermediate files. Statechart remains model-invocable so generated Claude verification skills can invoke the registered skill. Its upstream manual-only flag is omitted. Ketchup Video retains manual invocation and the outside-repository video write exception. Sharpen retains ordinary task execution and explicit rewrite-only requests; its upstream rewrite-only default is excluded.

Reflect shows the host-local destination before approval and copies only afterward. Interrogate retains read-only reviewers, cited findings that were not run, four output buckets and saved provider choices while adding disposable lead repros. Arena retains the released terminal-or-recorded-dropout contract. Cursor's top-ups, model substitutions, verifier waivers, relaxed Shipping gates, removal of Interrogate at PR-open, remote-store copying and nonlinear stack topology are excluded. README changes remain unapproved and unapplied. The ledger records each commit and the linked PR records observed native behavior and its limits.

The `c742dd6` Orchestrate rewrite is adapted for live PR/head/check reads before reports and concrete failure evidence before worker cancellation. Its retry-by-cause sentence defers to the saved provider policy, including explicit continuation authorization and writer inspection. The public `orch` CLI, stores, tests and guarded GitHub frontier remain supported on 1.x. Cursor Project/store mechanisms are unmapped here. Raw cloud/model selectors, owner Git writes, CLI deletion and guide-only prose are excluded. Existing agent supervision and durable bookkeeping remain separate. README is unchanged. [PR #179](https://github.com/arjitj2/open-pstack/pull/179) records the bounded native tests and their limits.

Earlier exclusions include Cursor's Benny automation, tutorial and sticky-mode UI, Cursor-only agent metadata, and Team Kit tools covered by host built-ins or bundled skills. The [historical port record](https://github.com/arjitj2/open-pstack/blob/5f0bb42dea46344c2f1961ebeebaeee135b49778/docs/reference.md#whats-deliberately-not-ported) records those source revisions.

## Port adaptations

Both parent apps load the same `plugins/pstack/skills/` tree and `hooks/session-start-context.md`. Claude Code uses `hooks/hooks.json`; the Codex manifest selects `hooks/codex-hooks.json`. See [Codex installation](README.md#codex) for the optional routing and trust controls.

When incorporating Cursor content, translate harness primitives at the existing boundaries:

| Cursor assumption | Port equivalent |
| --- | --- |
| `Task`, `generalPurpose`, and a per-call readonly flag | Claude `Agent`, `general-purpose`, and the access mode assigned by the parent |
| `AskQuestion` | Claude `AskUserQuestion` |
| Built-in `/babysit` | The bundled `babysit` skill; poteto-mode uses its Babysit playbook |
| `/create-skill` | `plugin-dev:skill-development` |
| Team Kit `control-cli` / `control-ui` | Claude built-in `run` / `verify` |
| Cursor cloud workers | Local background workers in isolated worktrees |
| Cursor transcript and skill paths | The corresponding host's transcript and skill locations |
| Cursor model selectors | Provider-qualified descriptors resolved by the parent |

[`codex-tools.md`](plugins/pstack/skills/poteto-mode/references/codex-tools.md) defines the Claude-to-Codex tool mapping. [`provider-dispatch.md`](plugins/pstack/skills/poteto-mode/references/provider-dispatch.md) owns native/external routing, models, permissions, billing, and recovery. Use those references when porting; do not add a second harness-specific skill tree. [NOTICE.md](NOTICE.md) identifies the imported components and port-authored work.

The `e5136d8` principles update keeps shared portable metadata and genuine negative-path/invariant contracts while adopting premise falsification, legitimate-state root causes, state reconciliation and refactor-resistant testing. Cursor-only guide prose stays in the pinned upstream reference.

The `99743e9` content update shortens Swarm, the migration and type principles, and Interrogate's lead judgment. Portable metadata, parent-owned dispatch, saved recovery, coverage requirements and external compatibility conditions remain in force. The upstream README table remains available through the pinned source link above.

The `ab1f702` Statechart tree is imported as the final upstream compiler rather than replaying its earlier JavaScript forms. The `disable-model-invocation: true` flag in its `SKILL.md` is not applied: a generated formal-verification skill invokes Statechart by name, and the flag blocks that model-origin route on Claude Code, matching the `4382e68`/`7b353f7` precedent above. Invocation stays on the registered host names `/pstack:statechart` and `$pstack:statechart`, and `statechart` joins the model-invocable invariant in `tests/skill-collision-repro.sh`. The skill documents the `TLA2TOOLS` and `JAVA` overrides and the networked mise first run, notes that a `--view` module executes with the user's permissions rather than inside a sandbox, and keeps upstream's rule that a passing check over 500 states writes no `chart.mmd`. The final tree's qualified-action and process-group reap fixes are included. `scripts/package.json` pins TypeScript and `@types/node` to the versions this repository already tests, adds a strict `typecheck` script, and carries a lockfile completed by `bun install`. Engine tests that need a real `TLA2TOOLS` jar still skip without one, and recorded replay output is not claimed as a live engine run.

The `3c0fdb4` Ketchup Video keeps `disable-model-invocation: true` and gains `agents/openai.yaml` with `allow_implicit_invocation: false`, matching the port's other manual-only skills. Rendering and writing outside the repository stays its sole write exception, and the final subtitle rules are unchanged.

## Decision ledger

[`maintenance/upstream-ledger.json`](maintenance/upstream-ledger.json) records every Cursor `pstack/` commit after the incorporated baseline. Each entry has one status:

- `pending`: catalogued but not yet decided.
- `adopted`: taken as written.
- `adapted`: taken with Claude Code and Codex changes.
- `excluded`: deliberately not taken.

Every final status needs a `reason` and an `evidence` link. `reviewed_through` is the last Cursor commit catalogued. It can move past commits that are still pending, and those entries stay listed until someone records a decision. The [maintenance issue](https://github.com/arjitj2/open-pstack/issues/1) reports the pending backlog.

## How automation proposes changes

The scheduled [catalog workflow](.github/workflows/upstream-sync.yml) runs every six hours. It compares Cursor `main` with `reviewed_through`. When `pstack/` has new commits, it opens one proposal pull request whose only change is `maintenance/upstream-ledger.json`: `reviewed_through` advances and each new commit appears as `pending`. The pull request body summarizes the proposal and links each source commit at its pinned Cursor URL. The workflow never imports or runs upstream code, never changes `plugins/`, and never merges.

A separate [validation workflow](.github/workflows/sync-candidate.yml) runs from trusted `main` with read-only credentials. It rebuilds the proposal with `fork-maintenance.py check-candidate`, confirms that the pull request head matches that rebuild exactly, and attaches the result as a commit status. If `main` advances, the old result no longer applies.

The weekly [report workflow](.github/workflows/upstream-health.yml) updates the maintenance issue. It flags aging pending commits for review. Skill Markdown counts as behavior; the classification is a review prompt, not proof of a defect.

Merging a proposal records the commits as pending. It does not adopt them.

## Review upstream changes locally

To add Cursor as a remote in a fresh clone, run:

```shell
git remote add cursor https://github.com/cursor/plugins.git
```

Fetch the source and compare it with the incorporated baseline:

```shell
git fetch cursor main
python3 scripts/upstream-audit.py --port HEAD --upstream cursor/main
```

The audit reads the baseline from the sync table and prints JSON. Changed paths are classified as matching the target, unchanged since the baseline, diverged, absent, or requiring distribution review. Blob equality is evidence, not approval. An empty `changes` list means the tracked upstream tree has not changed.

To preview the proposal that automation would open, run:

```shell
python3 scripts/fork-maintenance.py preview --base "$(git rev-parse HEAD)" --target "$(git rev-parse cursor/main)"
```

The preview prints the proposal body and the commit and branch that automation would create. It changes no files, refs, or GitHub state. To write the proposed ledger for inspection, add `--out-dir <dir>`. Use a directory outside the checkout. That option exports only `maintenance/upstream-ledger.json`.

To check the committed ledger, run:

```shell
python3 scripts/fork-maintenance.py check-ledger
```

## Adopt a change

1. Create or update a GitHub issue in `arjitj2/open-pstack` and branch from current `main`.
2. Read each pending upstream commit in order. Bring over its intent and content, then apply only the Claude Code and Codex substitutions listed under [Port adaptations](#port-adaptations).
3. Keep one shared `plugins/pstack/skills/` tree. Put harness translation in `codex-tools.md` and provider routing in `provider-dispatch.md`. Do not fork a skill per harness.
4. In the ledger, set each decided commit to `adopted`, `adapted`, or `excluded`, with a `reason` and an `evidence` link to the pull request. Keep existing entries. Update the affected provenance rows in `NOTICE.md`.
5. Advance the `Commit` and `Upstream version` rows above only when every earlier pending commit has a final decision and the adopted content is validated.
6. Bump the package version when packaged behavior changes. Update the `open-pstack version` row above, both plugin manifests, and `.claude-plugin/marketplace.json` together. `tests/skill-collision-repro.sh` checks that the four values match. `.agents/plugins/marketplace.json` has no version field.
7. Add a `CHANGELOG.md` entry for the new version with its Cursor baseline and pull request.
8. Run the checks in [CONTRIBUTING.md](CONTRIBUTING.md#validate-a-change). Install the exact candidate and test the changed behavior in every affected parent app, as [AGENTS.md](AGENTS.md) requires. Keep the pull request in draft until that evidence is recorded.
9. Merge with a server-enforced expected-head guard after review findings are addressed and required checks pass.

Do not merge the original contribution pull requests in Eric's repository as part of this work. Consider new fixes from that repository separately.

## Publish a release

`main` is the installation source, so a merged change reaches new installs before any tag exists. [AGENTS.md](AGENTS.md) owns that policy. A tag marks a tested checkpoint that users can pin or roll back to.

1. Confirm the release commit is on `main` and its `plugins/pstack` tree matches the tested candidate.
2. Apply [AGENTS.md’s release increment guidance](AGENTS.md#release-increment-guidance). Routine Cursor patch/minor catch-ups have standing authorization to increment this distribution’s patch/minor respectively and create a unique `vMAJOR.MINOR.PATCH` tag after validation. Cursor major bumps and incompatible port changes require owner approval. Changes outside routine catch-ups retain exact-version approval. Never move or rename a published tag, including `v1.4.1-arjit.*`.
3. Write release notes that name the Cursor version and commit from the sync table, the distribution changes, the validation evidence, known limits, and the previous tested tag. Link the tag-pinned `UPSTREAM.md` for adaptations and exclusions. Use the incorporated baseline, never `reviewed_through`.
4. Record the tag in [CHANGELOG.md](CHANGELOG.md).

A repository change that leaves the plugin package unchanged needs no new version or tag.

## Recover an interrupted check

1. Open [Actions](https://github.com/arjitj2/open-pstack/actions) and read the failed run.
2. Correct the reported cause, then rerun the workflow or start it with `workflow_dispatch`.
3. If the run reports an ownership or divergence error on a proposal branch, resolve that error. Do not reset or force-push a shared branch. A retry keeps human edits to an existing proposal, and a closed unmerged proposal is reported instead of silently recreated.

The workflows need GitHub Actions enabled and permission to create pull requests. GitHub can delay scheduled runs or disable schedules in an inactive public repository. If reports stop, check the workflow status and turn on failed-run notifications in your GitHub settings.
