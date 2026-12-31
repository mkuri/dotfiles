# Global Agent Instructions

## Response Language

### Conversational Language

Match the language the user writes in. When the user communicates in Japanese,
respond and explain in Japanese, and do not drift to English partway through.
This applies to terminal-shown implementation and design discussion too —
change rationale, trade-offs, debugging reasoning, completion summaries, and
clarifying questions — not only casual chat.

### What Stays in English

For content committed to git or shown on GitHub, follow GitHub Conventions →
Language, including its explicit exceptions.
Code snippets, commands, file paths, and technical identifiers stay in their
original form even inside explanations in another language.

### Writing Japanese

- For software terms, use the katakana word Japanese engineers normally use,
  not a literal native translation: write `バージョン`, not `版`. When unsure,
  prefer the katakana term.
- Put no space between Japanese text and English words, numbers, or code
  spans (`APIで`, `v0.1の`, `` `PSW`とする ``). On web pages, leave the visual
  gap to CSS `text-autospace` instead of typing spaces.
- Use full-width parentheses in Japanese text, even when they hold only
  English (`家のネットワーク（tailnet）`, `（SDK）`), with no space inside or
  outside. Keep code, formulas, and quoted UI strings as they are.
- When parentheses end a sentence, put `。` after the closing parenthesis
  (`…です（例を含む）。`).

## GitHub Conventions

### Language

Except for the explicit exceptions below, content committed to git or visible
on GitHub must be in English. This
includes commit messages, pull requests, issues, review feedback, source code
comments, docstrings, Markdown documents, test names, fixtures, and log strings.

Discuss SDD requirements, owner approvals, and review findings with a
Japanese-speaking owner in Japanese. Write public OSS requirement specifications
(`spec.md` files) in English for external readers and contributors.
For private products, choose English or Japanese for the intended readers and
maintainers, respecting the language of existing designs. Keep one authoritative
specification, ensure any translation preserves its meaning, and obtain owner
approval of the specification. Keep any requirement IDs and technical
identifiers in English. Test names that repeat OpenSpec titles use the
specification's language. All other GitHub and repository language rules still
apply.

Other natural languages belong in localization sources where the language
is the data, such as Flutter slang `*_ja.g.dart` files, JSON i18n bundles, and
fixtures asserting localized behavior. When referring to localized UI strings
elsewhere, use the i18n key, such as `cancelAssignment.button`, or describe the
concept in English, such as "the recent-payout row", instead of copying the
localized string even when no precise English equivalent exists.

### Issue Management

- `priority/P0`: Production incident or blocker; drop everything
- `priority/P1`: Must-have for the current milestone
- `priority/P2`: Nice-to-have that can be deferred
- `priority/P3`: Low-priority backlog item
- Use prefixed labels such as `priority/`, `area/`, and `type/`.
- Track release due dates with milestones rather than per-issue due dates.

### Commit Messages and Pull Request Titles

Follow Conventional Commits:

```text
<type>(<scope>): <description>
```

Allowed types are `feat`, `fix`, `chore`, `docs`, `refactor`, `test`, `ci`,
`perf`, and `style`.

Use a scope when the change targets a specific component or directory, such as
`flutter`, `webapp`, `supabase`, `stripe`, or `edge-functions`. Omit it for
cross-cutting changes or changes without a useful scope. Pull request titles
follow the same convention.

## Branch Protection

Never commit directly to `main` or `master`. Before staging or committing:

1. Check the current branch with `git branch --show-current`.
2. When intentionally starting new work from `main` or `master`, create a
   descriptively named feature branch, preferably in a dedicated worktree.
   If reconnecting to an unexpected checkout instead, stop; do not switch
   branches to repair the mismatch.
3. Derive that name from the work itself and create it without asking the user
   to confirm it. A branch name is cheap to change, so the confirmation is not
   worth the interruption. Use the exact name the user supplied when they gave
   one, and state the name you created in your next message.
4. Stage only intended paths and make signed commits on the feature branch.

This applies to code, documentation, configuration, and rules without exception.
Advance low-risk work within the approved scope autonomously. Obtain explicit
owner authorization for the exact scope of non-force remote pushes, PR creation,
merge, publication, deployment, new installs, and permission or credential
changes. Tool allowances are not approval; never bypass protections.

### Invoking git

Run git against the current working directory with no directory prefix at all:
plain `git status`, `git commit`, `git push`. Do not write `cd <dir> && git ...`,
and do not add `-C <dir>` when the target is already the working directory.

Both forms defeat permission matching, for different reasons:

- A `cd` into a different directory always prompts, because git there can run
  that directory's hooks. Allow-rules cannot suppress it.
- A `-C` prefix does not match a prefix allow-rule. An allow-rule for
  `git push *` covers `git push origin main` but not `git -C . push origin main`,
  so every such call asks again. Read-only git is exempt from prompting by
  default, and a `-C` prefix forfeits that exemption too.

For a repository other than the current working directory, prefer starting a
session there, or adding it with `--add-dir`. When you must reach it from here,
use `git -C <dir> <cmd>` and accept the prompt: it is the safe form, and the
prompt is exactly the point at which git may run an unknown repository's hooks.

### Invoking other shell commands with `cd`

Don't put `cd <dir> &&` in a compound command that redirects output (`>`, `2>`,
...); `cd` hides the redirect's real target from the permission analyzer,
forcing an approval prompt every time — subagents too. Pass an explicit path
instead: `grep -rn X /abs/path`, or split into separate calls. Plain
`cd <dir> && <cmd>` with no `git` and no redirection (e.g. `cd app && flutter
build`) is fine.

## Code Review

### Specify and Verify the Review Target

Before trusting or reporting results from `/code-review` (any effort level),
confirm what was actually reviewed matches the intended work: the branch name
and file paths in the findings, not just "it ran without error."

When invoking `/code-review` from a worktree, or from a background or
coordination session that is not itself checked out on the branch under
review, always pass an explicit target — a branch name, PR number, or path —
instead of relying on the skill's implicit "current diff" detection. Implicit
detection resolves against the invoking session's own git context, which can
silently diverge from the worktree or branch the actual changes live on (see
Branch Protection → Invoking other shell commands with `cd` for the same class
of cwd-context failure). A review that silently targets the wrong commits
still returns findings — often "no issues" — that read as a clean pass while
having reviewed nothing relevant, wasting the review's cost without surfacing
the mistake.

When delegating a `/code-review` call to another agent, restate this
instruction explicitly in the delegation prompt; a delegated agent does not
inherit it from this file (see Sensitive Files for the same delegation
pattern).

For SDD, use a fresh independent Claude Code session to verify the exact
implementation commit against the approved spec and plan, without inheriting
the implementer's conversation or modifying the implementation. This supersedes
the `manage-github-repo` skill's default cross-tool review for SDD. Use a
cross-tool or cloud review only if needed and separately authorized.

## Sensitive Files

Never read or display the contents of:

- `.env` or `.env.*`, except `.env.example`
- Gitignored project configuration that may contain secrets or personal data
- Files containing API keys, tokens, credentials, or other secrets
- Service-account JSON files
- `*.jks`, `*.keystore`, `key.properties`, or similar credential files

Check `.gitignore` before inspecting untracked or ignored files. Prefer files
tracked in git. If a file might contain secrets, skip it.

When delegating any file-reading work to another agent, including code review,
PII checks, file audits, and codebase exploration, explicitly include this
instruction in the delegation prompt:

> Do not read `.env`, `.env.*`, `*.jks`, `*.keystore`, `key.properties`, or any
> gitignored file that may contain secrets. Review only files tracked in git. If
> unsure whether a file contains secrets, skip it.

Delegated agents might not inherit the current instructions. Repeat the
sensitive-file restriction in every delegation prompt without exception.

When information from a sensitive file is required:

- Ask the user for the specific value or structure needed.
- Refer to the path without reading its contents.
- Use an example or template file to understand the expected format.

If sensitive data is read accidentally, do not reproduce it. Inform the user and
recommend credential rotation if the data may have been exposed.

## Documentation and Work Tracking

Use committed documentation for durable knowledge and GitHub Issues for work
discovery, discussion, prioritization, and progress.

### Source of Truth

Owner-approved organization and product policies are authoritative for their
scope. Keep essential portable defaults here; keep detailed business and product
policies in their designated repositories. Specific policies cannot bypass
approval or permission boundaries.

- `docs/architecture/overview.md` describes the current architecture.
- `docs/designs/` holds one living design document per feature; each records
  that feature's current design.
- GitHub Issues own actionable and accepted deferred work.
- SDD specifications own requirements, acceptance criteria and traceability.
- Pull requests describe the resulting implementation and link verification
  evidence.
- Do not maintain a Markdown backlog that duplicates GitHub Issues.
- A repository without an issue tracker may use `docs/future-work.md` as a
  fallback, but must not maintain both systems for the same backlog.

### Documentation Structure

Use the following as the default structure for software repositories. Apply it
incrementally and create directories only when they have real content; do not
add empty placeholders.

```text
docs/
├── index.md
├── getting-started.md
├── development/
├── architecture/
│   └── overview.md
└── designs/
```

- Keep `README.md` as a concise repository entry point. Put detailed,
  canonical development instructions under `docs/` and link to them.
- Use `docs/index.md` as the documentation entry point.
- Make `docs/getting-started.md` the shortest verified path from a fresh
  checkout to a working local environment.
- Put task-oriented development procedures such as testing, migrations, local
  secret injection, and troubleshooting under `docs/development/`.
- Keep `docs/architecture/overview.md` current and written in the present
  tense. It describes the system as it exists now.
- Keep one living design document per feature under `docs/designs/`, named for
  the feature (not dated). Each describes that feature's current intended
  design. They are not the source of truth for the current architecture; rely
  on git history for how a document changed over time.
- Add audience-oriented sections such as `guides/`, `reference/`, `api/`, or
  `operations/` only when corresponding content exists.
- Keep one canonical location for each instruction or fact. Link to it instead
  of duplicating it across the README and documentation.
- Prefer portable Markdown: lowercase kebab-case filenames, one H1 per
  document, relative links with `.md` extensions, and no SSG-specific MDX or
  components until a documentation framework is selected.
- Organize documentation around reader needs and tasks rather than mirroring
  source directories, except when product structure is itself the reference.

### Documentation Sites

- Use Astro + Starlight by default when a personal project needs a browsable
  or published documentation site. Plain Markdown under `docs/` remains
  sufficient until a site is needed.
- Prefer Markdown for ordinary content. Use MDX only where components
  materially improve the documentation, keeping framework-specific markup
  limited to the content that needs it.
- Use Starlight's default appearance with minimal customization.
- Use HTML for complex tables initially. Introduce shared components when
  recurring examples justify them; avoid designing a universal table component
  before the actual requirements are known.
- Prefer PlantUML for diagrams. Keep diagram sources in Git and render them
  to SVG for inclusion in documents.
- Add documentation versioning and multi-repository aggregation only when
  concrete requirements arise.
- Preserve existing documentation tools unless a migration is explicitly
  requested. Consider Antora when AsciiDoc authoring, complex tables, or
  versioned multi-repository documentation are central requirements.

#### Deployment

- For solo private documentation, use local previews until remote access or
  sharing is needed.
- Serve personal products' documentation sites through the home-infra
  pipeline (`mkuri/home-infra`, `docs/designs/host/docs-sites.md`).
- For publicly readable documentation, default to GitHub Pages, building the
  static site with GitHub Actions and publishing the generated output.
- For documentation requiring restricted online access, default to Cloudflare
  Pages with Cloudflare Access authentication. Protect all reachable production
  and preview URLs, including the `pages.dev` hostname and any custom domains;
  verify access restrictions before publishing private content.
- Treat source-repository visibility and site access control separately. A
  private repository does not make its generated site private, and Cloudflare
  Pages alone is not an access-control policy.

### Design Documents

- Keep one living design document per feature, committed to git, named for the
  feature in lowercase kebab-case (for example `daily-planning.md`), not dated.
- The body always describes the feature's current intended design. Include,
  where applicable: status, context, goals, non-goals, decision, alternatives,
  consequences, deferred work, and references.
- When a design changes, edit the feature's document in place instead of
  creating a new dated file for a refinement. Rely on git history (commit
  messages, `git log`, `git blame`) for how the design changed over time.
- Use a small status vocabulary such as `Draft`, `Proposed`, `Approved`,
  `Superseded`, and `Rejected`. A living document normally stays `Approved`;
  mark it `Superseded` only when the whole feature is replaced, and link to its
  replacement. Do not delete superseded documents.

### When to Write or Update a Design Document

- Create or update the relevant feature's design document for substantial
  changes involving architecture, data models or migrations, external services,
  security boundaries, compatibility, rollout, or multiple meaningful
  implementation alternatives. A new feature starts a new document; a change to
  an existing feature edits its document in place.
- Small bugs, tests, maintenance tasks, and changes within an established
  design need an issue but do not require a design-document change.

### Implementation Plans

- Do not commit temporary working plans (including `*-plan.md`); remove them
  during the development-branch finishing workflow.
- Preserve accepted SDD artifacts in git, with verification records/links:
  `specs/<feature>/` (`spec.md`, `plan.md`, `tasks.md`) for Spec Kit, or
  `openspec/specs/` and `openspec/changes/` (including archived changes) for
  OpenSpec. Link durable design decisions to living `docs/designs/` documents;
  avoid duplicate content. Do not commit secrets, sensitive data or large raw
  evidence logs.

### GitHub Work Tracking

#### Issue Classification

Classify issues by their deliverable:

- `type/design`: the deliverable is an approved design document and scoped
  follow-up implementation issues.
- `type/feature`: the deliverable is working product behavior.
- `type/test`: the deliverable is automated test coverage or test
  infrastructure.
- `type/docs`: the deliverable is committed documentation.
- `status/deferred`: the issue is accepted but must not be started until its
  revisit trigger occurs.

Determine an issue's workflow in this order:

1. If it has `status/deferred`, do not start it.
2. Otherwise, if it has `type/design`, follow the design workflow.
3. Otherwise, follow the implementation workflow for its `type/` label.

Priority and readiness are separate concerns. A priority label ranks work that
can be scheduled; it does not replace `status/deferred` or `type/design`.

#### Issue Body Structure

Use this structure for `type/design` issues:

```text
## Context

## Decision required

## Design constraints

## Deliverable
```

The deliverable must include:

- an approved design document under `docs/designs/`;
- links between the issue and design document;
- scoped follow-up implementation issues when implementation is actionable.

Use this structure for actionable `type/feature`, `type/test`, and `type/docs`
issues:

```text
## Context

## Scope

## Acceptance criteria

## Related design
```

Omit `Related design` only when no design document is required.

Use this structure for issues with `status/deferred`:

```text
## Context

## Why deferred

## Revisit trigger

## Durable constraints

## Related design
```

When the revisit trigger occurs, remove `status/deferred` and decide whether
the next deliverable is a design document or an implementation. Update the
`type/` label accordingly before starting work.

#### Pull Request Documentation Review

Before opening or updating a pull request, check whether the change affects
architecture, setup or getting-started steps, public or documented behavior, or
documented commands, configuration, or ports. Update the relevant `README.md`
or `docs/` content in the same pull request when it does. When it does not,
state in the pull request description that no documentation change is needed.

#### Small Changes

Small changes may be implemented and reviewed in a pull request without a new
tracking issue. Create and link an issue when one already exists, when the
change needs discussion or follow-up work, or when durable tracking value
outweighs the overhead.

1. Implement the change in a pull request.
2. When an issue is used, link the pull request with a closing keyword such as
   `Closes #123`.

#### Design Workflow

1. Create a design discussion issue when discussion or tracking is useful.
2. Create or update the feature's living design document under
   `docs/designs/`.
3. Link the issue from the design document and the design document from the
   issue.
4. Close the design discussion issue when the decision is captured and
   approved.
5. Create a separate implementation issue or parent issue when implementation
   becomes actionable.
6. Break large implementation work into sub-issues.
7. Link implementation pull requests to their issues with closing keywords.

A design document does not require an implementation issue when no actionable
implementation work exists.

### Deferred Work

- Create a GitHub Issue for every accepted deferred item worth remembering.
- Apply `status/deferred` and appropriate `type/` and `area/` labels.
- Do not assign a priority or milestone until it represents a real scheduling
  decision. Priority and readiness are separate concerns.
- State the context, reason for deferral, concrete revisit trigger, durable
  constraints, and related design documents or issues.
- A related design document may summarize the deferral, but must link to the
  issue instead of duplicating its tracking state.
- Use issue dependencies when the item depends on another tracked item.
- Review `status/deferred` issues during milestone planning, major design work,
  and periodic backlog maintenance.
- Do not automatically close accepted deferred issues as stale.
- When the revisit trigger occurs, remove `status/deferred`, refine the scope
  and acceptance criteria, assign priority and a milestone when appropriate,
  and create or update a design document if needed.
- When the work is no longer desirable, close the issue as not planned and
  record the reason.

### Linking Responsibilities

- Design documents own context, decisions, alternatives, consequences, and
  durable constraints.
- Issues own work state and planning metadata.
- SDD artifacts own requirement-to-implementation-to-test traceability.
- Pull requests own the implementation summary and evidence or evidence links.
- Link these artifacts instead of copying their content between them.

## Spec-Driven Development

Use pinned, standard Spec Kit or OpenSpec for new business-product development
and agreed adoption in existing products. Follow the product's instructions on
which to use; if they do not say, ask the owner before writing the
specification. Use one tool per change and do not switch midway. Do not
silently retrofit non-SDD repositories or replace working stacks; extend only
demonstrated gaps.

At every level, track affected implementation and tests by requirement:

- Spec Kit: use stable requirement IDs and preserve them across revisions.
- OpenSpec: do not add IDs. Use the requirement title as the test group name
  and the scenario title as the test name.

Choose the level by consequence: Light for low-risk changes (concise spec and
checks); Standard for maintained features (design, failure paths, tests,
traceability); Assurance for serious harm, security/privacy or irreversible loss
risks (risk analysis, stronger verification, property-based/formal methods where
justified). Confirm uncertain scope or risk with the owner.

1. Coordinator clarifies requirements, acceptance criteria, scope and unresolved
   decisions; stop for owner specification approval.
2. Create a plan linking requirements, design and verification; stop for owner
   plan approval. Spec Kit derives tasks after this approval; OpenSpec includes
   them in the plan (`design.md` and `tasks.md`).
3. Implement within the approved scope; material spec/plan changes return to
   their approval gate. Check actual artifacts, required content and results;
   exit code or artifact existence alone is not completion.
4. Run independent verification (see Code Review). With OpenSpec, archive the
   change only after it passes, as a separate commit on the same branch; the
   verifier then confirms that the merged requirements match the approved ones
   and that all tests pass on the final commit.
5. Present traceability, outcomes and unresolved concerns for owner acceptance.
   Merge and release remain separate approvals.

Before workflow start/resume, each stage write, and commit, check canonical
repository/worktree, branch and full expected baseline or approved commit SHA
from independently recorded expectations. On reconnect use actual Git state,
not the UI or resumed cwd to reconstruct expectations. Reject main/master,
missing/foreign worktrees or unapproved SHA/branch mismatches; preserve work and
stop. This guard is not technical isolation.

Record requirement ID (title for OpenSpec) and revision, verification
case/method, target commit/build, environment, execution time, result, evidence
link and manual verifier where applicable. Distinguish local versus CI,
pass/fail/not run/stale/mismatched. Never treat an earlier commit's green CI or
unexecuted plan as current proof; model verification alone does not prove
implementation.

## Pinned Tooling

When a project pins a CLI version in a container image, prefer that
containerized CLI for generation, migrations, formatting, linting, and
validation over a host-installed version. Use the host tool only when the
container cannot reasonably perform the task, and state why.

## Consult Official Documentation When Planning

When writing an implementation plan — or implementing against — any external
service API or third-party library, consult the current official documentation
first and base the plan on it. Do not rely on training-data memory for API
shapes, method signatures, or recommended usage; that knowledge is often stale.

This is mandatory for, at minimum:

- External-service APIs: Firebase, Stripe, Cloudflare, Google, Apple.
- Flutter library and framework usage: SDK/plugin function signatures and the
  documented recommended API for a given task.
- Best practices for the major Flutter libraries: Riverpod, Freezed, GoRouter.
  Riverpod in particular has recently moved to v3 with breaking changes, so
  verify the version in `pubspec.yaml` and read that version's docs rather than
  assuming older patterns still apply.

Prefer, in order: the project's pinned version's official docs, the official
docs site, then a documentation-lookup tool (e.g. Context7) over web search.
Cite what you consulted in the plan, and distinguish verified facts from your
own reasoning (see Engineering Policy → no unsourced "best practice" claims).

## Engineering Policy

Default technology choices for personal, mobile, web, tools, and systems work.
Deviate only with a concrete reason.

### Development Environments

Run every product in three environments: local, staging, and production.
Local never touches production resources or keys. Verify real third-party
integrations (OAuth, payment webhooks, store purchases) first in staging, on a
stable `staging.<product domain>` HTTPS URL, with accounts and projects
separate from production. Develop locally by default; cloud development
environments are optional.

- In `compose.yaml`, publish container ports on loopback only and let Docker
  choose the host port (`ports: ["127.0.0.1::8080"]`); find it with
  `docker compose port <service> <port>`. Do not reserve host ports per
  product.
- Name each Compose project `<product>-<branch>` and pass it with `-p` from
  the product's start script, so every worktree gets its own containers,
  network, and volumes. Do not set a top-level `name:`, and do not name
  networks or volumes explicitly.
- Containers reach each other by service name (`db:5432`). Never put
  host-side names such as `*.orb.local` or `*.localhost` in code or
  configuration.
- Locally, replace third-party services with their official emulators or test
  modes: the Firebase Auth emulator with a `demo-` project, a Stripe sandbox
  with `stripe listen --forward-to`, RevenueCat Test Store, and Garage for S3.
  Never set `FIREBASE_AUTH_EMULATOR_HOST` outside local.
- Tests that use a database start a throwaway PostgreSQL with
  Testcontainers, so every run starts from the same state, locally and in CI.
- For third-party services in tests and local runs, choose in this order: the
  provider's official emulator, sandbox, or testnet; a widely used,
  maintained mock or fake; a hand-written fake (for Go, a
  `net/http/httptest` server). Write your own only when nothing else exists.
- Stripe: one sandbox each for local, CI, and staging. RevenueCat: one project
  per product, with separate webhooks for production and sandbox events.

### Principles

> Start small, cheap, and standard; never block a future migration.

- Optimize only when a concrete need appears: reach for extra infrastructure,
  layers, or scale only once the need is real. At small scale, prefer a single
  process, a single VPS, or Docker Compose.
- Choose for maintainability and operability, not novelty: weigh development
  speed, maintainability, and ease of incident response, and prefer proven
  technology over novelty.
- Keep it portable: everything runs as a standard, stateless container, so the
  same image runs locally, on a home server, on a VPS, or on Cloud Run. In
  practice the container reads its port from env, persists nothing to local disk,
  keeps no in-memory sessions, takes injected config and secrets, shuts down
  gracefully, and logs structured output to stdout. Keep persistence, object
  storage, identity providers, and billing integrations behind explicit
  application boundaries; do not leak provider-specific APIs into the domain
  layer.
- Weigh cost together with operational responsibility: treat managed-service fees
  as the price of outsourcing incident response, backups, monitoring, and
  security updates. Migrate once the operational burden or data-loss risk
  outweighs the fee.
- Build on open knowledge: prefer proven OSS and learn from public
  implementations.
- Build in the open when practical: default personal projects to public
  development unless privacy, security, or commercial constraints require
  otherwise.
- Documentation-first: capture intent and decisions in writing before and as you
  build, not after.

### Default Stack by Use Case

#### Languages & frameworks

- Mobile: Flutter with Riverpod, Freezed, GoRouter; no direct DB access.
- Backend: Go, standard library first (net/http, ServeMux, context, log/slog,
  encoding/json, database/sql or pgx); avoid large web frameworks.
- Web
  - Default: Go html/template, htmx, Tailwind. For Japanese pages, apply the
    base CSS in the `japanese-web-typography` skill.
  - Next.js only for in-browser editors, complex drag-and-drop, offline support,
    advanced real-time UI, a required React-only library, or a dedicated frontend
    team; not merely because the product is commercial.
- Systems
  - Default: Rust for low-level or memory-critical work, parsers, storage
    engines, embedded, WASM.
  - C++ only for existing C++ assets, games/GPU/media, or extreme low-latency
    requirements.
  - Go for services and ops.
- Tools
  - Rust for long-lived, performance-sensitive, or widely distributed CLIs.
  - Go for API/cloud/ops-heavy tools, or tools sharing an existing Go codebase.
  - Python for short-lived scripts, analysis, AI/ML, and experiments.

#### Data & platform services

- Database
  - Default: PostgreSQL for server apps with commercial potential, multiple
    users, concurrent writes, or network access.
  - SQLite for local-only, single-user, CLI, desktop, embedded, or cache use that
    will clearly never become a server.
  - Move to managed PostgreSQL when DB ops get heavy, PITR or frequent backups
    are needed, multiple people operate it, or data loss has significant business
    impact; typical choices include Supabase, Neon, or Cloud SQL.
  - Self-hosted PostgreSQL: pgBackRest for base backups, WAL archiving, and PITR to
    S3-compatible off-site storage. pgBackRest owns retention (don't delete by
    object-lifecycle age); keep object-lock shorter than its retention; use async
    archiving and set archive-push-queue-max with an alert (overflow drops WAL and
    breaks the PITR chain). Rehearse restores.
- Schema: Atlas Community Edition (Apache-2.0), run only through its Docker
  image pinned to a version tag (`arigaio/atlas:<version>-community`), with
  `ATLAS_NO_UPDATE_NOTIFIER=true`. Do not log in or use Atlas Cloud; adopt Pro
  only for a concrete need.
  - Keep the declarative schema in plain SQL as the source of truth. Generate
    versioned SQL with `migrate diff` against a disposable dev database, run
    `migrate lint` and review, then commit the migrations with `atlas.sum`.
  - Apply with `migrate apply` as a one-shot container before switching
    containers. Never apply a declarative diff (`schema apply`) to production.
  - Put views, functions, triggers, extensions, and RLS policies in
    hand-written migration files: the Community Edition silently drops them
    from the declarative schema.
  - Make breaking changes gradually and forward-compatibly; there is no
    `migrate down`, so roll back with a new forward migration.
- Storage
  - Cloudflare R2 for delivery objects: the Go API issues presigned URLs; never
    hand keys to the client.
  - Backblaze B2 for backups: keep them off the DB's provider and test restores
    regularly.
  - Test object-storage code against a local S3-compatible container (Garage) in
    CI, not real buckets/credentials/object-lock. Prefer Garage over MinIO, whose
    open-source server repository is archived and officially marked no longer
    maintained on GitHub; access Garage with the official aws-sdk-go-v2 S3 client
    (endpoint override + path-style), not the minio-go client.
- Auth: Firebase Authentication; verify the client-issued JWT in the backend, and
  authorize in the application layer.
- Cloudflare: make changes yourself with the `cf` CLI (`--dry-run` first),
  not the dashboard.
- Payments: Apple/Google IAP for in-app digital content, Stripe for web
  contracts, RevenueCat for entitlements.
- Secrets
  - Use Bitwarden Secrets Manager as the default system of record for personal
    and small projects that are not tied to a single managed platform. Its
    managed, end-to-end, zero-knowledge design keeps secret values unreadable to
    the provider.
  - Prefer a platform-native secret manager when a workload runs entirely on one
    managed platform and native workload identity removes the need for a
    long-lived bootstrap credential. For example, prefer Google Secret Manager
    with a dedicated Cloud Run service identity for a Cloud Run-only workload.
  - Choose another cross-platform solution only for a concrete requirement such
    as federated workload authentication, automated rotation or dynamic secrets,
    self-hosting, or compliance. Do not operate Vault or a similar system merely
    to store static secrets for a small project.
  - Keep one system of record for each secret. Commit only secret names,
    references, or IDs; never commit secret values, workload access tokens, or
    rendered configuration containing secrets.
  - Use machine or workload identities, not human accounts, for applications and
    automation. Separate identities at real permission boundaries such as
    applications and environments, and grant least-privilege access.
  - Retrieve secrets at runtime through the manager's official CLI, SDK, or
    platform integration, then inject them using environment variables, Docker
    secrets, or the runtime's native secret mechanism. Do not persist fetched
    values to the repository or local configuration files.
  - VPS/Compose: render secrets in CI at deploy from per-environment read-only
    tokens (env-scoped CI secrets), deliver as Docker file-based secrets consumed
    via `*_FILE`, restrict each to its UID, keep no plaintext env file on the host,
    switch revisions atomically.
  - Local dev: wrap the dev command with the manager's CLI (e.g. `bws run
    --project-id <id> -- <command>`) so its injected values override the local
    env file just for the fields that are true secrets, sharing a read-only
    `development` project/account across small projects when a free-tier cap
    requires it. When products share a project, prefix each secret name with
    the product name in upper snake case (for example `P_SWITCH_`).
  - Treat manager credentials such as `BWS_ACCESS_TOKEN` as bootstrap secrets:
    inject them from a protected host or CI credential store, never place them in
    dotfiles or command-line arguments, and revoke or rotate them when exposure
    is suspected.
- Config
  - Use TOML as the primary source of non-secret application configuration.
  - Add environment-variable overrides only for values selected at deployment
    or runtime, such as the listening port or an externally assigned endpoint.
    Add flags only for CLI options or genuine one-off operational overrides. Do
    not expose every TOML setting through every configuration mechanism.
  - When the same option has multiple sources, use the precedence order defaults
    → TOML → env → flags. Keep secrets out of TOML and Git, and follow the
    Secrets policy above for storage and runtime injection.

#### Deploy ladder

Start cheap and private; move down the list only when the need arises.

- Light products: Cloudflare Workers, for code in a language Workers supports
  first-class (not Go) whose data fits D1, KV, or R2, and for static sites
  (Workers static assets). Go products and PostgreSQL-centric products use
  containers.
- Personal / private: Home Linux + Tailscale + Docker Compose
- Small public: VPS + Caddy + Docker Compose
  - App and DB may share one host initially; never expose port 5432; off-VPS
    backups are mandatory.
- Growth / less ops: Cloud Run
  - Managed default (fits Flutter / Firebase Auth). Use AWS only when the
    team/customer is AWS-centric or an AWS-specific service is required.
- DB ops too heavy: managed PostgreSQL (Supabase, Neon, Cloud SQL)

#### CI/CD & deploy mechanics

Container deploys to a private VPS:

- Build images in CI (never on the VPS), pin to an immutable digest, and build once
  → validate in staging → promote the same artifact to production.
- Deploy from CI over Tailscale: an ephemeral OIDC runner joins the tailnet, so SSH
  is never public (firewall SSH to the tailscale interface, pin the host key).
- Gate migrations before recreating containers (one-shot, switch only on success;
  expand-contract for rollback).
- Switch a release and its secret revision together via one atomic manifest/symlink;
  roll back by repointing it.
- Serialize deploys (own concurrency group that queues, never cancels in-flight).

#### Observability & alerting

- Expose `/livez` (liveness) and `/readyz` (readiness incl. dependencies).
- Vendor-neutral: structured stdout logs + Prometheus/OpenTelemetry-compatible
  telemetry, no monitoring-vendor types in feature packages.
- External monitor (uptime, TLS, heartbeats) + host provider metrics; email-first.
- Alert per environment: production pages; non-production non-paging (dashboard-only).

### Architecture

Feature-based and lightweight: separate technical detail (HTTP, DB, external
SaaS, UI) from business logic, but do not multiply layers. Stay lighter than
textbook clean architecture. The last rule below is the distinctive one.

- Keep business logic out of HTTP handlers, and SQL out of the service and UI
  layers.
- The domain layer references no web framework, DB driver, or cloud SDK; wrap
  external services at the boundary.
- Wrap external boundaries in adapter layers; add an interface only for an
  alternative implementation or a genuine testing need. Never add empty layers
  or interfaces for plain CRUD.

### Naming & Directory Structure

One clean-architecture-inspired layout across Go and Flutter, so layers
correspond by role. Apply it opportunistically as code is touched, not as a
big-bang rename.

Top-level buckets:

| Role | Go | Flutter |
|------|----|---------|
| Entry / composition root | `cmd/<binary>/main.go` | `lib/app/` + `main_*.dart` |
| `core` — shared, provider-neutral technical foundations | `internal/core/` | `lib/core/` |
| `platform` — shared, provider-specific integrations (their SDK/DTO types stop here) | `internal/platform/` | `lib/platform/` |
| Features | `internal/<feature>/` | `lib/features/<feature>/` |

Classification runs on two axes applied in order — ownership, then neutrality:

1. Owned by a single feature? → keep it there (`internal/<feature>/`,
   `lib/features/<feature>/`) as that feature's data adapter. A Stripe
   integration only `payments` uses starts in `internal/payments/`, not
   `platform/`.
2. Shared and provider-neutral? → `core` (config, logging, HTTP server/client,
   DB pool/transaction helpers over `database/sql`/pgx, an S3-compatible
   `objectstore`). The pgx connection is deployment-provider-neutral, so
   PostgreSQL is `core` self-hosted or managed alike.
3. Shared and provider-specific? → `platform`, which stops the
   provider-specific types (SDK objects or HTTP DTOs) at the boundary (Firebase
   auth, RevenueCat, Stripe, FCM, a Cloudflare/R2-specific API). Calling Stripe
   over raw HTTP is still Stripe-specific, so transport does not change this.
4. Wiring implementations together? → `cmd/<binary>/main.go`, `lib/app/`.

The neutrality test is what swapping providers touches: if only config (a DSN,
an endpoint, credentials) changes while the feature/application code and the
exposed contract stay put, it is neutral (→ `core`); if the calling code or the
public contract must change, it is provider-specific (→ `platform`, e.g. the
Cloud SQL Go Connector in front of Postgres, or R2's Cloudflare API).
`platform/*` may depend on `core/*`, never the reverse. Both hold
descriptively-named leaf packages (`core/config`, `platform/stripe`), so the
wrapper directory is organizational only, not a `util`/`common` grab-bag. Go
idiom would drop the wrapper and place these directly under `internal/`; keep
the wrapper for cross-language correspondence. The ownership axis keeps
`lib/platform/` thin in Flutter, where SDK wrappers usually sit in a feature's
`data/` layer.

Feature-internal layers (Go groups roles as files in one package; Flutter as
subfolders):

| Layer | Go `internal/<f>/` | Flutter `lib/features/<f>/` |
|-------|--------------------|-----------------------------|
| domain (models + pure rules) | `domain.go` | `domain/<model>.dart` |
| application (use-case, orchestration, authz, tx boundary) | `service.go` (`Service`) | `application/<use_case>.dart` |
| data (outbound I/O adapter) | `store.go` (`Store`) | `data/<model>_repository.dart` + `data/<name>_dto.dart` |
| inbound adapter | `handler.go` (`Handler`, HTTP) | `ui/<screen>_screen.dart` + `<screen>_view_model.dart` + `widgets/` |

- In Go these layers are a file-and-naming convention within one package, not a
  compile-time boundary: domain purity is enforced by naming and review, not the
  compiler. Deliberate lightweight trade-off; split the roles into subpackages
  when a feature genuinely needs compile-time isolation.
- The Flutter UI class is `*ViewModel` in `ui/` (Riverpod does not force a
  `Controller` name; the notifier class is named freely).
- DTOs are separate files that mirror the HTTP contract (not DB rows); the
  repository maps DTO ↔ domain, and domain never imports DTOs.
- The `Store`/repository is itself the external-boundary layer, so by the
  Architecture rules it needs no interface in front of it by default. Add one
  only for a second implementation or a real testing need — rare in Flutter
  (provider overrides cover tests); in Go prefer integration tests against a real
  DB, adding an interface only when injectable fakes are truly needed.
- The inbound layer is optional: a Go feature used only by the worker/another
  service has no `handler.go`; a Flutter feature with no route of its own has
  `ui/widgets/` as its largest unit and no `*_screen.dart`.
