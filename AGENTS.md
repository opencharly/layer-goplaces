# AGENTS.md — layer-goplaces

Standalone candy repo for the `goplaces` layer — the Google Places API CLI,
`go install`ed from source into the user's `GOPATH` bin. The candy lives in
`charly.yml` at the repo root: the `golang` require, the `env:`/`path_append:`
wiring, the `run:` install step, the `check:` assertions, and the embedded
`skill:` entity projected into the marketplace corpus as
`/charly-tools:goplaces`.

Canonical files:

- `charly.yml` — the `goplaces:` candy entity and the `goplaces-skill:` skill
  entity.
- History: `git log` (one squash commit per PR, at its CalVer tag); read it before
  changing baked checks.
- `.github/workflows/tag-on-merge.yml` — the CalVer tag at every merge commit.
- `README.md` — user overview only; never agent guidance.

## Load these skills first (R0)

- `/charly-tools:goplaces` — the owning skill. The `go install` path and
  verification. Load before editing or troubleshooting the layer.
- `/charly-image:layer` — the candy authoring reference (`charly.yml` schema,
  `plan:` step verbs incl. `check:`/`run:`, per-distro `distro:` arms,
  package/repo sections, `env:`/`path_append:`). Load before editing any entity
  field or plan step.

## Build / validate / test

- The merge gate is the **org-wide** `charly/pr-validator` (required check
  `validate / validate`, defined in `opencharly/.github`); this repo has **no
  per-repo candy gate** and ships only `.github/workflows/tag-on-merge.yml`.
- The candy's `plan:` `check:` steps are the functional evidence; they must stay
  valid on every distro arm they run on. Scope a distro-specific check in the
  command itself — the check runner does not honour runner-level
  `exclude-distro` fields.

## Modify this repo

- Edit the `goplaces:` candy entity AND the `goplaces-skill:` skill entity in
  `charly.yml` together. The skill is the projected usage source, so a behaviour
  change not mirrored in the skill leaves the corpus stale.
- The install is a `run:` step (`go install …@latest`); behaviour claims belong
  in the `plan:` as an observable `check:` step, and in the skill body.
- Keep the `env:`/`path_append:` wiring and the `check:` file paths in sync.

## Landing

- PR-only. Every change lands through a pull request; the org-required
  `charly/pr-validator` validates the diff and body and arms native auto-merge
  on PASS. Direct pushes to `main` are blocked.
- History is `git log`: one squash commit per PR, whose message is the PR title and
  body, at its CalVer tag.
- The authoritative rulebook is the umbrella `AGENTS.md` in
  `opencharly/opencharly` and `charly/AGENTS.md` in the charly repo. Do not
  restate its rules here.
