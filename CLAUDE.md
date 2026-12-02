# CLAUDE.md

Instructions for Claude Code and other coding agents working in this repository.

**Status: scaffold only.** The package layout, the entry point (`--help` works), one smoke test per module and CI exist. There is no product behaviour yet: every module holds only its responsibility line, and starting the service exits with "not implemented yet: see #14". A command marked planned below is not real yet; do not report it as passing until the ticket that introduces it has merged and you have run it.

## Product

An offline notebook for exact algebra in one real variable. A learner or developer types an expression into a browser cell, picks Simplify, Evaluate, Differentiate, Solve or Plot, and gets an exact result together with the x values it excludes. Notebooks are saved as append-only revisions in a local SQLite file, reopened after a restart, and protected from silent stale overwrites. The service listens on loopback only and makes no external requests.

## Source of truth

| Topic | Document |
|---|---|
| Scope, grammar, acceptance, fixtures, batch order | [docs/PRD.md](docs/PRD.md) |
| Runtime contract, exact algebra, plotting, persistence, fixtures | [docs/TECHNICAL_SPEC.md](docs/TECHNICAL_SPEC.md) |
| Module map and contract freeze points (layout scaffolded, contracts planned) | [docs/architecture.md](docs/architecture.md) |
| Ticket order and acceptance | epic [#1](https://github.com/jortega0033/computer-algebra-notebook/issues/1) and its children |

If a document and a ticket disagree, stop and say so in the issue; do not pick silently. The fixtures in the technical spec are expected results, not observed ones. When a fixture first runs, record what the implementation actually printed.

## Stack and constraints

- CPython 3.12 or newer, standard library only. Exact arithmetic with `fractions.Fraction` and `int`. No pip or npm dependency in the runtime, no build step, no framework. SymPy is allowed only as an optional, pinned, offline checker for staged verification, never in the runtime and never fed raw learner input.
- SQLite through the standard `sqlite3` module for notebooks and revisions.
- Local HTML, CSS and browser JavaScript, no bundler, no CDN. Assets and fixtures ship in the repository.
- Bind to `127.0.0.1` only. Zero external requests. Writes need a same-origin check. Request size, input size and compute work are all capped. Storage paths are chosen by the app, never taken from a request.
- Input is data. It is parsed with a grammar into a typed tree. Never `eval`, `exec`, `compile` or `ast.literal_eval` learner input. Labels, results and errors reach the page as text (`textContent`), never as HTML.
- Starting caps (documented defaults, see the technical spec): 1,024 characters, 256 nodes, depth 32, polynomial degree 24, 2,048 bits per intermediate integer, exponent 0 to 12, 513 plot samples.
- Platforms: develop on Windows, verify on Linux in CI. Use `pathlib`, no shell scripts in the product, no POSIX-only calls.
- Everything written in this repository is in English. User-facing copy is plain and specific.

## Commands

Run from the repository root. Use `python3` where `python` is not Python 3 (Linux).

| Purpose | Command | Status |
|---|---|---|
| Run the test suite (standard `unittest`, no extras) | `python -m unittest` | works (smoke tests only; ticket #2 children add the real ones) |
| Show the command line usage | `python -m algebra_notebook --help` | works |
| Start the service on loopback | `python -m algebra_notebook --data-dir ./notebook-data --port 8765` | planned: starts in ticket #14; until then it exits non-zero with "not implemented yet" |
| Open the bundled demo | click "Open demo" in the page at `http://127.0.0.1:8765/` | planned: introduced by ticket #15, extended by ticket #7 |
| Clean-checkout check list | documented in `docs/verification.md` | planned: introduced by ticket #7 |

There is no lint, format or build step. Do not add one without an owner decision.

## Module boundaries (files exist as stubs, see docs/architecture.md)

Dependencies point downward only; a lower module never imports a higher one.

1. `service` (HTTP, request guards, static files) and `static/` (browser UI) are the only layers that touch the network or the page.
2. `operations` (simplify, evaluate, differentiate, solve, and the plot operation) and `plotting` (exact-grid sampling, discontinuity classes, series, which `operations` calls) take a typed tree and return a structured result or one diagnostic.
3. `algebra` (rational polynomials, reduced rational expressions, excluded-value set, canonical formatting) is pure and exact.
4. `parser` (tokens, grammar, typed tree, spans, limits) is pure and does no algebra.
5. `store` (notebooks, cells, revisions, compare-and-set head) knows nothing about algebra.

Invariants that apply to every ticket:

- Exact until display: floats appear only for plot coordinates, after exact evaluation, with non-finite values guarded.
- The excluded x values always travel with a result. Cancelling a common factor never drops an exclusion.
- Failure is a typed diagnostic with a class (syntax, unsupported, domain, limit), a message and, when the failure comes from the input text, an input span. Request-level failures (rejected Host or Origin, malformed JSON, oversized body, unknown route) carry a class and message but no span. No stack trace reaches a response or the page.
- Limits are checked before allocation where practical.
- A save names the revision it is based on. A stale save returns a conflict and changes nothing.
- Output is canonical and deterministic: reduced fractions, positive denominators, stable ordering.

## Git workflow

- `main` is the default branch and is protected. Never commit to it and never force-push.
- One ticket, one branch, one pull request. Branch name `ticket-<issue number>-<short-slug>`, created from an up-to-date `main` in a worktree inside the project: `git worktree add .claude/worktrees/<issue number> -b <branch> origin/main`, then `cd` into it and run every later command, including `gh pr create` and `gh pr ready`, from there. A worktree outside the project folder is not allowed: the session working directory would stay on clean `main` and the gate hook would not see the changed files.
- Small commits in English, imperative mood. Do not commit `.env`, a notebook data directory or any `*.sqlite*`/`*.db` file.
- The pull request body starts with `Closes #<number>` and lists the evidence below. Agents open pull requests; only the owner merges.
- Do not publish, tag, release or deploy.

## Evidence before a ticket is called done

Say "done" only after all of these exist, and put them in the pull request:

1. Every acceptance criterion of the ticket, each tied to a test name or a recorded manual step.
2. The exact commands you ran (at least `python -m unittest` once it exists) and their observed output. Never report a result you did not see.
3. For any UI change, the documented Chrome flow: what an agent could run itself (HTTP-level tests, a scripted or headless run) with its observed output (typed input, visible result, excluded values, errors), and the steps the ticket marks as manual listed under "Owner checks" in the pull request. Keep the keyboard path for any new control.
4. For a fixture from the technical spec, the value the implementation printed next to the expected one.
5. Code Reviewer, then Reality Checker, on the full diff and the recorded evidence, with their verdicts. Reality Checker checks that the documented checks were run and passed and that CI is configured to run them.
6. CI green on the pull request, which is opened as a draft after the gates, before it is marked ready for review.
7. For any UI change, the changed screens checked against [docs/ui-quality.md](docs/ui-quality.md), and user-facing copy and pull request text run through the `unslop` skill.

Anything that could not be run is listed as not run, with the reason.

## Ticket implementation: agent roles run automatically

When asked to implement, continue or finish a GitHub issue, follow the playbook in [`.claude/skills/implement-ticket/SKILL.md`](.claude/skills/implement-ticket/SKILL.md). Claude Code loads it on its own for ticket work; `/implement-ticket <issue number>` starts it by hand.

Delegate to the project subagents in `.claude/agents/` without waiting to be asked:

- **Before coding:** Software Architect, as its description says.
- **While coding:** the implementing role that matches the files being changed.
- **After coding:** each specialist reviewer whose trigger matches the change.
- **On every ticket, before it is called done:** Code Reviewer, then Reality Checker.
- The session that wrote a change does not count as its reviewer.
- List the roles that ran and their verdicts in the pull request description under "Agent roles run".

Each role's `description` ends with a "Use proactively ..." sentence, which is what makes Claude Code delegate to it without being told. Each role file starts with a section "In this repository" written for this project (stack, planned files, commands, checklist, what does not apply); that section and this file override the generic upstream text below it. The five reviewer roles (Software Architect, Application Security Engineer, Accessibility Auditor, Code Reviewer, Reality Checker) are limited to `Read, Grep, Glob`, so the caller gives them the diff, the acceptance criteria and the recorded command output. Role provenance is in [`.claude/agency-agents/README.md`](.claude/agency-agents/README.md).

## Delivery workflow

- **Start:** the owner runs `/next-ticket`, the normal entry that claims the ticket and sets its labels (driver: [`.claude/skills/next-ticket/SKILL.md`](.claude/skills/next-ticket/SKILL.md)); there is no scheduler and nothing starts ticket work by itself. The playbook is [`implement-ticket`](.claude/skills/implement-ticket/SKILL.md).
- **Order:** local checks, then Code Reviewer and Reality Checker, then `gh pr create --draft`, then CI on the draft, then `gh pr ready` once CI is green and a comment on the issue with the CI run link. Work is done on leaf tickets only: a `tracking` parent is never picked, and the pull request of its last open sub-issue also says `Closes #<parent>`. After the draft pull request is pushed the session ends its turn with "Draft pull request #N is waiting for CI" and reads `gh pr checks` once when woken; it never polls. Acceptance steps that need a person go under "Owner checks" in the pull request.
- **Review gate hook:** [`.claude/hooks/role_gate.py`](.claude/hooks/role_gate.py) blocks `gh pr create` and `gh pr ready` until both gate roles ran after the last code edit (documentation-only changes pass). `ROLE_GATE=off` in the environment Claude Code is started from switches it off for that session; only the owner does that.
- **Permissions:** [`.claude/settings.json`](.claude/settings.json). Documented commands are allowed; force pushes, pushes to `main`, `gh pr merge`, releases and reads of `.env` are denied; edits to CI, agent configuration and Loop files ask first (anchored rules for the root and any-depth rules `**/.claude/...` so copies inside a ticket worktree ask too; edits made through a shell are not covered, so a ticket must not change agent configuration).
- **CI:** [`.github/workflows/ci.yml`](.github/workflows/ci.yml) runs `python -m unittest` and the gate self-test on Linux and Windows with Python 3.12 and 3.13. Every required check must be green before a pull request is marked ready.
- **Templates and labels:** [pull request template](.github/pull_request_template.md), [ticket template](.github/ISSUE_TEMPLATE/implementation-ticket.md). Ticket labels: `status:ready`, `status:blocked`, `status:in-progress`, `needs-decision`, `tracking` (a parent with sub-issues; never picked).
- **Changelog:** every ticket pull request adds a line under `Unreleased` in [CHANGELOG.md](CHANGELOG.md).
- **UI and writing quality:** [docs/ui-quality.md](docs/ui-quality.md) (ten binding rules); skills `ui-ux-pro-max` and `unslop` in `.claude/skills/`. Visual system: the Pipenzo Flow look tokens in `algebra_notebook/static/tokens.css`, described in [docs/design-tokens.md](docs/design-tokens.md); new UI uses them and adds no colour literals. Linking, serving and font rules are in that doc.
- **Decisions:** [docs/owner-decisions.md](docs/owner-decisions.md) records what the owner decided. An agent that finds a decision blocking a ticket stops and says so.
- **Merging and releasing:** only the owner merges and releases ([docs/RELEASING.md](docs/RELEASING.md)). Security reports: [SECURITY.md](SECURITY.md).

<!-- sdlc-kit:tools start -->
## Tools: one per job

Each job has one tool. Do not run a second tool for the same job, and do not install other skills or plugins in a ticket. Where a user-level skill and a repository skill do the same job, use the repository one.

| Job | Tool | Rule |
|---|---|---|
| Ticket flow | `/next-ticket`, `/implement-ticket`, Loop triage | Leads. Other skills help inside a ticket; none of them picks, splits or merges tickets. |
| End-to-end technical spec | `/tech-spec` (owner-started): architecture, infra, backend, data, DevOps, frontend, security, privacy, observability, cost, one specialist per section | Before the first ticket and before a change to a boundary, data model, deployment or cost. |
| Specs and design documents | Elephant-Goldfish: Spec drafts with fresh-eyes reviewers (`/egm:egm-draft`, `/egm:egm-review`), and the drift report that compares documents with the code (`/egm:egm-drift-report`) | Its reviewers are extra readers, not a gate. |
| Test-first work | `tdd` | Use for any ticket that changes behaviour. |
| Hard bugs and slow paths | `diagnosing-bugs` | Before guessing at a fix. |
| Module boundaries | `codebase-design` | When a ticket adds or changes an interface or a seam. |
| Open logic or UI question | `prototype` | Throwaway code on its own branch, never merged. |
| Milestone retrospective | `/retro` (owner-started; reads `writing-for-agents`) | After each milestone: propose changes to checks, standards and `CLAUDE.md`; the owner decides. |
| Code security review | `/security-audit` (owner-started, Cloudflare): reads the code for exploitable bugs and proposes the smallest fix | Before a release and on changes to auth, permissions, data access or parsing, only on this repository's own code. Without an OS sandbox (no network, empty environment) it only reads source; never give it real secrets. Start with the `quick` profile or a budget: one run finds about half of what several find. Its validators need WSL, Linux or macOS. |
| Code quality | Code Reviewer and Reality Checker | The gates decide; nothing replaces them. |
| UI | `ui-ux-pro-max` to start a screen, `docs/ui-quality.md` to check it | Binding for every changed screen. |
| Copy | `unslop` | User-facing text, documentation and pull request text. |

Third-party tools and their licences: [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).

## Stop rules

These limits override any "repeat until", "look again", "NEEDS WORK by default" or "only after both gates passed" wording in skills, playbooks and role files.

- One prompt, one ticket. When the ticket is handed off, end the turn. Never start another ticket on your own.
- A finding is material only if it is a bug, a security problem, a failed acceptance criterion or a failing check. Everything else goes into the pull request as a follow-up and does not reopen the work.
- Specialist reviewers (the roles run after coding, before the gates) run once.
- Code Reviewer and Reality Checker run at most two rounds each; round two is the review after the last fix. After round two make no further code edits. If a material finding is still open, hand off anyway as the playbook says (a draft pull request, or a report when no pull request was asked for or GitHub cannot be reached): both gates having run on the current diff is enough. List the finding under "Open findings" and end the turn.
- Reality Checker checks only the ticket's acceptance criteria against the evidence and passes when every criterion has evidence. "NEEDS WORK by default" and "2-3 revision cycles" in its role file do not apply.
- CI: at most one fix push per ticket. It gets one review round of each gate on the new diff; if CI is still red after that, stop and report.
- Stuck: when the same check fails three times in a row, or a fix undoes an earlier fix, stop and report what blocks you.
- Never poll, sleep or watch. To wait for something outside the session, end the turn.
<!-- sdlc-kit:tools end -->
