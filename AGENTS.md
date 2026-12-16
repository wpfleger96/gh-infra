# Fork `dev` branch notes

This section is **dev-branch only**: it must never be committed to `main` or to any branch opened as a PR to `babarot/gh-infra`. Everything after it is upstream's own `AGENTS.md`, kept unchanged.

## Fork workflow

Two remotes:
- `origin` → `wpfleger96/gh-infra` (personal fork)
- `upstream` → `babarot/gh-infra` (canonical)

Every fix or feature follows this pattern:

1. Create a worktree from `upstream/main` (not `dev`):
   ```
   git worktree add .worktrees/<sanitized-branch> -b wpfleger96/<type>/<slug> upstream/main
   ```
2. Implement and commit in the worktree.
3. Push to the fork and open a PR: `wpfleger96:<branch>` → `babarot/gh-infra:main`.
4. **Also merge into `dev`** so the change is available for dogfooding immediately:
   ```
   git checkout dev
   git merge wpfleger96/<type>/<slug> --no-ff -m "chore: merge <slug> into dev"
   git push origin dev
   ```

All four CI workflows in `wpfleger96/github-config` build gh-infra from the `dev` commit SHA pinned in that repo's `.gh-infra-ref`. After every push to `dev` (and especially after a rebuild/force-push), bump `.gh-infra-ref` to the new `dev` HEAD. Before force-pushing a rebuild, tag and push the old `dev` (`dev-backup-<date>`) so the SHA still pinned in `.gh-infra-ref` stays fetchable.

## Stacking PRs

When a fix targets code that only exists in an open upstream PR (not yet in `upstream/main`), base the fix branch on that PR's branch instead of `upstream/main`:

```
git worktree add .worktrees/<sanitized-branch> -b wpfleger96/fix/<slug> <base-branch>
```

Still open the upstream PR targeting `babarot/gh-infra:main`. GitHub recomputes the diff dynamically: once the base PR merges, the stacked PR's diff shrinks to just the new changes. Note the stacking relationship in both PR descriptions (`Stacked on #N`).

## What `dev` carries

Open upstream PRs merged into `dev` (update as PRs merge):
- #321 secret scanning: `security.secret_scanning` / `security.secret_scanning_push_protection`, read from and PATCHed through the repository's `security_and_analysis`

Merged upstream (no longer carried separately on `dev`):
- #164 commit message templates (released in v0.16.0)
- #203 FileSet changes matched by their FileSet, and #210 `actions.enabled: false` sends only `enabled` (released in v0.15.2)
- #161 `plan --diff` and #167 executable file mode
- #152, #158 (released in v0.13.1)
- #159 silent-accept detection, #163 retry on HEAD conflict, #170 `${ENV_*}` secret resolution, #176 `allow_auto_merge` through `merge_strategy` overrides, and #177/#178 (upstream's re-landing of the closed #169), all released in v0.14.0

Not carried:
- #160 `when:` clause / `conditional_spec` was closed by the maintainer. `dev` no longer has it; github-config uses separate public and private RepositorySet files instead.

## Rebuilding dev

`dev` = `upstream/main` + every open PR branch merged in with `--no-ff` + this section prepended to upstream's `AGENTS.md`. When upstream merges PRs, rebuild `dev` from `upstream/main` rather than keeping pre-review copies of merged work on `dev`:

```
git tag dev-backup-<date> origin/dev && git push origin dev-backup-<date>
git -C .worktrees/dev checkout -B dev upstream/main
git merge --no-ff -m "chore: merge <slug> into dev" <branch>   # per open PR, stack order
# AGENTS.md: put this section (from the backup) back above upstream's current AGENTS.md, update it, commit
git push --force-with-lease=dev:<old dev SHA> origin dev
```

Rebase open PR branches onto `upstream/main` first so `dev` merges resolve against current upstream code. `rerere` is enabled, so a rebase may silently reuse a resolution recorded against an older `dev`; diff every "Resolved ... using previous resolution" file against the original commit before continuing. After the merges, run the `mise.toml` `test` and `lint` tasks (`mise run test`, `mise run lint`; without mise, run the commands in those tasks directly), then force-push to `origin/dev` and bump `.gh-infra-ref` in github-config.

## Key code notes

- **`applyToRepo`** (`internal/fileset/gitapi.go`): checks `isNoopCommit` first, picks `commitViaGraphQL` or `commitViaGitDataAPI` as a `commitFunc` (`needsGitDataAPI` is true only when a change has `ModeChanged()`), renders the commit message, creates the PR branch for `via: pull_request`, then retries only the commit on HEAD conflicts (`maxCommitRetries`), and opens the PR after the loop.
- **`isHeadConflict`**: matches the GraphQL `Expected branch to point to ... but it did not` error and the Git Data API ref update's `Update is not a fast forward`.
- **Commit messages**: `resolveCommitMessage` (`internal/fileset/apply.go`) renders the template; `commitViaGraphQL` splits the result into headline and body, `commitViaGitDataAPI` sends the full message as is.

## No commit trailers

Git is already configured with the maintainer's identity. Do NOT add `Co-authored-by` or `Signed-off-by` trailers to commits in this repo.

## Worktree naming

Branch `wpfleger96/feat/executable-files` → worktree `.worktrees/wpfleger96-feat-executable-files` (replace `/`, `\`, `:` with `-`).

---

# AGENTS.md

## Design Principles

`plan` is the only review in the workflow gh-infra is built for (plan on a pull request, apply on merge), so every change must keep these three rules. The user-facing version is `docs/src/content/docs/introduction/principles.md`; keep both in sync.

1. `apply` does what `plan` shows. Every change `apply` makes is in the plan, and nothing else. What GitHub would reject is caught by `validate` or `plan` (for example in `repository.ValidateDependencies`), not found at `apply`; a setting GitHub silently does not save is caught after the PATCH (`verifyPatchResponse`) and reported as failed. A setting or file that cannot be read is reported and its repository left out, never compared as absent or at its default; a repository that fails at plan is left out whole, its Repository and its FileSet changes alike. When order matters (create before FileSets, archive last), `apply` keeps it and the plan lists changes in that order. `apply` does not read state back and re-plan, except for one change: in a repository the same apply created, the deletion of GitHub's default labels the manifest does not declare (`repository.IsDefaultLabelsDeletion`, ADR-009) reads them once GitHub has made them. A `via: pull_request` FileSet for a repository with no commits (or one the same apply creates) is planned as a push (`fileset.PushToEmpty`), and `apply` delivers each repository as its plan says.
2. What a manifest leaves out is left alone. A field not in the manifest is not compared and not sent. Collections are additive; labels, rulesets, branch protection, Actions policies and autolinks delete undeclared entries only with `reconcile: authoritative` and the collection present. Secrets, variables and milestones never delete. For settings the API replaces as a whole (branch protection, rulesets, the rules of an Actions policy), `apply` reads the current object and sends it back with only the manifest's fields changed, including fields gh-infra does not model.
3. After `apply`, `plan` shows no changes. One apply converges. Anything a run cannot apply is said in the plan (for a new repository: `repository.CreateNotes`), never left for a later surprise. A `via: pull_request` FileSet keeps showing its changes until the pull request is merged, by design. gh-infra does not change an already archived repository except to unarchive it, as a rule of its own (some GitHub APIs still accept writes there; do not rely on them): such changes, FileSet changes included, fail that repository at plan (`archivedChangesError`, `fileset.ArchivedErrors`), and the fake GitHub refuses every write to it.

### Keeping them

- The property tests run plan, apply and plan again against a fake GitHub that holds state in the API's JSON shape and fails on commands it does not know: `internal/repository/apply_property_test.go`, `apply_property_rules_test.go`, `apply_property_policies_test.go`, `apply_property_new_test.go`, with the fake in `fakegithub_test.go`, `fakegithub_rules_test.go` and `fakegithub_policies_test.go`. A new field, setting or resource gets a case there, and the fake learns any GitHub behavior it depends on (what GitHub rejects or fills in).
- Check that a new test catches what it covers: break the code on purpose, see the test fail, then restore it.
- `go test` has no terminal, so the spinner runs in its plain fallback; test the spinner model (`internal/ui/refresh.go`) directly for anything about its progress or ending.
- Rules for specific areas are in `.claude/rules/*.md` (command output, skills and docs sync, mocks, GitHub Actions, ADRs, renames). They apply to every agent, not only Claude.

## Package Responsibilities

| Package | Role |
|---|---|
| `cmd` | Cobra CLI command definitions and flag handling |
| `internal/infra` | Orchestrator — drives plan, apply, import workflows |
| `internal/fileset` | File-set resolution, templating, patching |
| `internal/importer` | Import logic: match existing repos, reverse-template, write YAML |
| `internal/repository` | Per-repository state, diff, plan, apply, export |
| `internal/manifest` | YAML manifest parsing, validation, type definitions, source expansion, and GitHub identity resolution |
| `internal/gh` | GitHub CLI (`gh`) runner abstraction |
| `internal/ui` | Terminal UI: printer, diff viewer, progress, confirm |
| `internal/parallel` | Generic concurrent map utility |
| `internal/logger` | slog-based structured logger |
| `internal/yamledit` | In-place YAML node editor (preserves formatting) |

## Package Dependency Rules

The internal packages form a clean DAG (no circular dependencies). Respect the following layering:

```
Layer 0 (leaves):  logger, parallel, yamledit   — no internal imports allowed
Layer 1:           gh (→ logger), ui (→ logger)
Layer 2:           manifest (→ gh)
Layer 3:           fileset (→ manifest, gh, parallel), repository (→ manifest, gh, logger, parallel)
Layer 4:           importer (→ fileset, repository, manifest, gh, yamledit)
Layer 5:           infra (→ orchestrator, may import all above + ui)
Layer 6:           cmd (→ infra, ui, manifest, gh, logger, fileset)
```

Key constraints:
- `internal/ui` must NOT depend on domain packages (manifest, repository, infra, etc.) — it is a pure presentation layer
- **Domain packages (repository, importer, fileset, manifest) must NOT depend on `internal/ui` in production code** — the dependency DAG is strictly top-down. When domain packages need progress/diagnostic callbacks, they define their own interfaces and receive implementations from `infra` (Layer 5). Do NOT "unify" these interfaces into `ui` — that would leak presentation concerns into the domain layer. (Test files (`*_test.go`) may import `ui` for test helpers such as formatting utilities; this does not affect the production dependency graph.)
- `internal/manifest` must NOT depend on upper layers — it is the manifest/schema layer and also owns manifest-adjacent resolution logic (for example source expansion and GitHub identity resolution)
- `internal/infra` is the orchestrator; other internal packages must NOT depend on it (except cmd)
- Leaf packages (logger, parallel, yamledit) must NOT import any internal package
- `cmd` should access workflow/domain logic through `infra` where practical. Small direct imports of lower layers are acceptable for thin CLI concerns such as validation/path resolution or shared CLI-only types (for example `manifest` in `validate`, `fileset` for diff-entry helpers).
