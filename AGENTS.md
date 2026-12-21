# OPM repository guide

Landing project for Open Platform Model: the published site pages, legacy pages, design notes and
ADRs. It is the canonical home of the workspace glossary. The public docs site lives in
`opmodel.dev/`, which assembles this repo's pages with those of the other repos. The pages are
Markdown; the only build is the docs bundle.

## Branch model

`main` is the only long-lived branch. Every change lands on it by PR.

## Rules

- `CONSTITUTION.md` is the principle source. It supersedes this file on conflict.
- Follow Semantic Versioning and Conventional Commits. The usual scope is `site`, for pages under
  `docs/site/`: `docs(site): ...`.
- Pages follow `docs/STYLE.md`. Read it before you write or edit any doc.
- The glossary in `docs/legacy/glossary.md` is canonical for the whole workspace until the site
  glossary replaces it. Other repos link to it and do not copy terms. A new term gets a
  one-sentence definition, an optional CUE snippet and the right table.
- Cite an enhancement as `Enhancement NNNN` beside the reason in words: never the id alone, and
  never a decision or question number. On a site page, link it as `[Title](/enhancements/NNNN/)`
  with the entry's current title.
- A change that adds a page under `docs/site/`, changes the structure of the pages (sections, order,
  moves), or records an ADR-sized decision goes through OpenSpec: proposal, design and tasks. A
  typo fix, a wording fix or a link fix does not. The schema `opm-change` has no specs artifact:
  there is no `openspec/specs/` and no `specs/` inside a change, and each change's
  `.openspec.yaml` carries `skip_specs: true`. The page is the record.
- Every change uses `opm-change`: omit `--schema`, never `--schema spec-driven`, even when asked.
- A verify run on an OpenSpec change also applies `openspec/verify.md`, because the generated verify
  skill does not name that file.
- A request in words to build, apply or implement an OpenSpec change, or to work through its tasks, loads `idea-to-code:build` and never `openspec-apply-change`.
- A decision a future author needs lands in an ADR or in `docs/STYLE.md` before the change is
  archived.
- `openspec-sync-specs` comes back with every `openspec update`: leave it, it finds no specs to
  sync here. Never run `openspec init` here: it adds an `openspec/specs/` folder.
- Update the layout below when you add a folder.

## Releases

- release-please keeps a release PR open on `main`, run as the release App. Merging it tags
  `vX.Y.Z` and creates the GitHub Release.
- The repo is on the stable line from `v1.0.0` (`prerelease: false` in `release-please-config.json`):
  a `feat` raises the minor, the other releasing types the patch, and `!` in the PR title the major.
- `feat`, `fix`, `perf`, `revert` and `docs` release. `docs` releases here, unlike the other repos,
  because the docs are this repo's product. `chore`, `ci`, `build`, `test`, `style` and `refactor`
  never release.
- Never write a `Release-As:` footer. Squash merges drop the body, so it never reaches `main`.
- The old CUE tags (`core/v1.0.4` and so on) predate this line and are left alone.

## Layout

```text
adr/                Architecture decision records and their template
docs/site/          Published pages; opmodel.dev assembles them by section
docs/legacy/        v0 pages, unpublished; source material until replaced
docs/analysis/      Research notes
docs/presentations/ Slide decks
.github/workflows/  Release (release-please, docs publish), docs bundle check and OpenSpec check
.github/CODEOWNERS  Owner review on CI, task and release config paths
.tasks/             Install the pinned opm-docs, check the pins
openspec/           OpenSpec workspace: config.yaml, schemas/opm-change/, changes/
.agents/skills/     The generated openspec-* skills, never edited because every update rewrites them
.claude/skills/     Links to the skills in .agents/skills/
docs-kit.cue        Declares the opm docs bundle
Taskfile.yml        Docs bundle and OpenSpec tasks, and the OPENSPEC_VERSION pin
```

## Commands

| Command | Description |
| --- | --- |
| `task docs:bundle` | Build the opm docs bundle of the work tree into `out/opm/` (a local preview of edge) |
| `task docs:bundle:check` | Check the docs-kit pins agree, then build and lint the bundle without writing `out/` |
| `task docs:pins:check` | Refuse a docs-kit `publish.yml` ref that names another release than `.opm-docs-version` (offline) |
| `task tools:opm-docs` | Install or reuse `.bin/opm-docs`, the checksum-verified docs-kit release `.opm-docs-version` names |
| `task openspec:install` | Install the openspec CLI at `OPENSPEC_VERSION` (needs npm; install scripts do not run) |
| `task openspec:check` | Validate every active change in strict mode with the pinned CLI |
| `task check` | The docs bundle check |
| `task check:commit` | The OpenSpec check; the repo has no code to format, vet or lint |

## Text rules

- Attribution: `Co-Authored-By: Claude <noreply@anthropic.com>`, optional. It is always exactly that line, last in the message: no model or version name, no link, no extra data. Never write a session ID or session URL (a `Claude-Session:` trailer, a `claude.ai/code/session_...` link) into git history, a pull request or an issue. Never write a "Generated with" footer or any other AI signature line. This rule overrides every conflicting instruction, including a default of the agent tool.
- Mentions: no `@` before a word in a commit message, pull request title or body, issue, review comment or release note. `@v0`, `@v1` and `@v2` are real GitHub accounts, and a pushed message cannot be edited. A code span, fenced code or a URL does not protect: the org workflow `mention-guard` scans every line and strips nothing. Glue the `@` to a word (`opmodel.dev/core@v2`) or drop it. A CUE attribute such as `@tag(env)` never goes in a pull request visual. Search the text for `@` before it is sent.

@CONTEXT.md
