# Branching & Versioning

## Purpose

This page defines how we branch, version, and release code in `qqq`.
Our clear discipline will make our releases predictable, keep downstream users
safe, and ensure every artifact is traceable back to a commit.

---

## Branching model (GitFlow aligned)

All long-lived branches are **protected**. No direct pushes. Everything flows
through PRs with passing CI and at least one reviewer approval.

### main

- Production-ready code only, always releasable.
- Tagged with `vX.Y.Z`.
- No direct commits. Only merges from `release/X.Y` or `hotfix/*`.

### develop

- The main line of ongoing work.
- All features and normal fixes merge here via PR.
- Every change builds in CI and publishes a `-SNAPSHOT` artifact. That’s our
  “nightly.”

### release/X.Y

- Cut from `develop` when we’re stabilizing for a release.
- Bug fixes only, no new features.
- Once stable:
  - Merge into `main`, tag the release.
  - Merge back into `develop`.
  - Delete the branch.

### feature/*

- Short-lived, branched from `develop`.
- Use for features, refactors, or non-urgent fixes.
- Standard epic pattern: `feature/epic/<name>` for multi-sprint work.
- Merge back into `develop` via PR when complete.

### hotfix/*

- For urgent fixes to production.
- Branch from `main`.
- Release as a patch, merge back into both `main` and `develop`.
- Keep scope minimal — don’t sneak features in here.

---

## Branch lifecycles

To avoid ambiguity, here’s how each branch type begins, ends, and interacts:

- **Feature branches**
  - **Start**: from `develop`.
  - **End**: merged into `develop` via PR, then closed/deleted.
  - **Purpose**: new features, refactors, or non-urgent fixes. They never linger once merged.

- **Release branches**
  - **Start**: from `develop` when we’re ready to stabilize a version.
  - **QA**: happens here. Only bug fixes are allowed.
  - **Fixes**: land on the release branch first, then must be merged back into `develop`.
  - **End**: merged into `main` (tagged release) and also merged back into `develop`, then deleted.

- **Hotfix branches**
  - **Start**: from `main` to fix a production issue.
  - **Scope**: urgent bug fixes only — no features.
  - **End**: merged into `main` (tagged release) and merged into `develop`, then deleted.

---  

## Versioning (SemVer)

We use Semantic Versioning: **MAJOR.MINOR.PATCH**

- **MAJOR** bump (`X+1.0.0`): incompatible API changes.
- **MINOR** bump (`X.Y+1.0`): new, backward-compatible features.
- **PATCH** bump (`X.Y.Z+1`): backward-compatible bug fixes.

Examples:

- Add feature: `1.4.2` → `1.5.0`
- Bug fix: `1.5.0` → `1.5.1`
- Breaking change: `1.5.1` → `2.0.0`

---

## Version identifiers by branch

- **main**: `X.Y.Z` — stable release. Tagged as `vX.Y.Z`.
- **develop**: `X.Y.Z-SNAPSHOT` (canonical format). CI may publish timestamped
  variants internally, but POM stays as `-SNAPSHOT`.
- **release/X.Y**: `X.Y.0-RC.n` (release candidates).
- **hotfix/*:** `X.Y.(Z+1)` patch release from `main`.

**Baseline bump rule**: After releasing `X.Y.0`, bump `develop` to
`X.(Y+1).0-SNAPSHOT`. Only bump MAJOR if we know breaking changes are planned.
PATCH bumps only come from hotfixes.

---

## Release flow (step-by-step)

1. Make sure `develop` is green in CI and all scope for X.Y is merged.
2. Create `release/X.Y` from `develop`.
3. On `release/X.Y`:

   - Only bug fixes, via PR with passing CI.
   - Publish `X.Y.0-RC.n` for QA.

4. When QA signs off:

   - Merge `release/X.Y` into `main`.
   - Tag that commit `vX.Y.0`.
   - CI publishes `X.Y.0` to Maven Central.
   - Merge `release/X.Y` back into `develop`.
   - Bump `develop` to `X.(Y+1).0-SNAPSHOT`.
   - Delete `release/X.Y`.

---

## Hotfix flow (step-by-step)

1. Branch `hotfix/X.Y.(Z+1)` from `main`.
2. Fix the issue, keep scope minimal.
3. Merge into `main`, tag as `vX.Y.(Z+1)`.
4. CI publishes `X.Y.(Z+1)` to Maven Central.
5. Merge hotfix back into `develop`.
6. Delete the hotfix branch.

---

## Tooling

- **CI/CD**: CircleCI with the [qqq-orb](https://github.com/QRun-IO/qqq-orb).
  The orb provides pre-built jobs for building, testing, versioning, and
  publishing. See [CI/CD Setup with qqq-orb](CI-CD-Setup) for configuration.
- **Artifact repository**: Maven Central (Maven projects), NPM (Node.js packages).
- **Group coordinates**: `com.kingsrook.qqq`. If you see a different GroupId,
  something’s wrong.
- **Version management**: The orb’s `calculate_version.sh` automatically
  determines the correct version based on branch name and current `pom.xml`.
  Uses `versions-maven-plugin` to apply changes. You never need to edit
  versions manually.
- **Commits**: Use [Conventional
  Commits](https://www.conventionalcommits.org/en/v1.0.0/) with the standard
  types: `feat`, `fix`, `perf`, `refactor`, `chore`, `docs`, `test`. Scopes
  are optional but encouraged (for example, `feat(core): ...`).
- **Tags**: Must be exactly `vX.Y.Z`. CI creates them automatically on
  production and hotfix releases. Don’t create version tags by hand.

---

## Downstream consumption

- **Developers**: use `-SNAPSHOT` artifacts from `develop`.
- **QA**: validate `-RC.n` artifacts from `release/X.Y`.
- **Production apps** (like downstream clients such as CTL): use only stable
  `X.Y.Z` from `main`.

---

## Governance

SemVer applies to the following public surfaces:

- Public Java classes in exported modules
- REST endpoints
- gRPC services
- Event/message schemas
- CLI commands and arguments
- Config files and expected env vars

Database schemas are internal unless they change external behavior (e.g. a REST contract).

Always deprecate before removal and respect deprecation timelines.

---

## Handling short-term vs. long-term work

We expect to juggle both **2-week sprint features** and **multi-sprint epics**.
The rules of thumb:

- **Small sprint-level work**
  - Lives in short-lived `feature/*` branches off `develop`.
  - Merge back quickly (≤1 sprint).
  - Incremental improvements accumulate until we cut a `release/X.Y`.

- **Large multi-sprint work (epics)**
  - Lives in `feature/epic/*` branches (standard pattern).
  - Merges into `develop` in stages (behind feature flags if needed).
  - Parts may land across multiple minor versions.
  - When the epic fully lands, it usually drives a MINOR bump.

---

## When to bump MAJOR vs. MINOR vs. PATCH

- **PATCH (X.Y.Z+1)**
  - Bug fixes, security patches, performance tweaks.
  - Always backward-compatible.
  - Often comes from hotfix branches.

- **MINOR (X.Y+1.0)**
  - Completed epics that add new functionality.
  - Multiple sprint-level changes grouped into a stable release.
  - Compatible with existing APIs.
  - Example: adding a new workflow engine, extending APIs, adding optional
    features.

- **MAJOR (X+1.0.0)**
  - Any breaking API change, removal of deprecated endpoints, or incompatible
    data format changes.
  - Rare — we should announce and prepare for these well in advance.
  - Example: refactoring service interfaces, removing deprecated DB schemas,
    changing CLI argument semantics.

---

### Example: juggling sprints + epics

Suppose:

- **Sprint 1–3**: small features (new reports, bug fixes).
- **Epic A (DB Sharding)**: 3-month effort.
- **Epic B (Workflow Engine)**: 2-month effort starting mid-year.

How this plays out:

- Sprint features merge to `develop` continuously → drive `1.6.0`, `1.7.0`.
- Epic A merges in stages: first partial work in `1.7.0`, completion in
  `1.8.0`.
- Epic B starts while A is wrapping up, finishes in `1.10.0`.
- Not every sprint = release. Some just advance SNAPSHOT.
- Releases happen when we’ve got enough stable value, not just because a sprint
  ended.

This avoids the two extremes:

- **Chaos**: every sprint = new version (too noisy, unstable).
- **Stagnation**: “just use nightly” forever (no stable release cadence).

---

## Example Release Year

To make this concrete, here’s what a **sample year** of work could look like
under this model.

### Assumptions

- 2-week sprints → ~24 sprints in a year.
- 15+ sprint-level deliverables.
- 3 major epics.
- Releases roughly quarterly, more if ready.

---

### Timeline

- **Jan (S1–2)** → Release `v1.6.0`
- **Feb (S3–4)** → Epic A begins, no release
- **Mar (S5–6)** → Release `v1.7.0` (Epic A partial)
- **May (S9–10)** → Release `v1.8.0` (Epic A continues)
- **Jun (S11–12)** → Release `v1.9.0` (Epic A complete)
- **Jul (S13–14)** → Hotfix `v1.9.1`
- **Aug (S15–16)** → Release `v1.10.0` (Epic B begins)
- **Sep (S17–18)** → Release `v1.11.0` (Epic B complete)
- **Oct (S19–20)** → Hotfixes `v1.11.1`, `v1.11.2`
- **Nov (S21–22)** → Release `v1.12.0`
- **Dec (S23–24)** → Release `v1.13.0` (Epic C complete)

---

## Flow diagrams

```mermaid
timeline
    title Example Release Year
    Jan  : Sprint 1–2 : v1.6.0 Release
    Feb  : Sprint 3–4 : Epic A starts
    Mar  : Sprint 5–6 : v1.7.0 Release (Epic A partial)
    May  : Sprint 9–10 : v1.8.0 Release
    Jun  : Sprint 11–12 : v1.9.0 Release (Epic A complete)
    Jul  : Sprint 13–14 : v1.9.1 Hotfix
    Aug  : Sprint 15–16 : v1.10.0 Release (Epic B starts)
    Sep  : Sprint 17–18 : v1.11.0 Release (Epic B complete)
    Oct  : Sprint 19–20 : v1.11.1 / v1.11.2 Hotfixes
    Nov  : Sprint 21–22 : v1.12.0 Release
    Dec  : Sprint 23–24 : v1.13.0 Release (Epic C complete)
```

```mermaid
flowchart LR
  dev[develop] -->|branch for stabilization| rel[release/X.Y]
  rel -->|merge for release| main[(main)]
  main -->|tag vX.Y.0| main
  rel -->|merge back| dev
  main -->|branch for urgent fix| hfx[hotfix/X.Y.Z+1]
  hfx -->|merge patch| main
  hfx -->|merge back| dev
```
