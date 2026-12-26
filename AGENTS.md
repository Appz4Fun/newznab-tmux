# Codex routing

These model rules apply to Codex subagents only; Claude uses `CLAUDE.md`. Keep the human-selected main-session model unchanged. Delegate bounded independent work when useful; do small coupled work directly.

| Delegated task | Model | Effort |
| --- | --- | --- |
| File/symbol inventory, source lookup, log summarization, mechanical edits | `gpt-6-luna` | `high` |
| Bounded Rust implementation or focused correctness review | `gpt-6.1-sol` | `medium` |
| Cross-service debugging, transaction reasoning, concurrency fixes | `gpt-6.1-sol` | `high` |
| Ambiguous architecture, security boundaries, release/storage safety review | `gpt-6-astra` | `high` |

- Choose complexity by uncertainty, interacting state, and failure impact; a short diff can require the strongest route.
- Set both `model` and `reasoning_effort` explicitly on native `spawn_agent`; use `fork_turns="none"` with a self-contained brief when overrides require it. Command-line children use `--model` and `-c model_reasoning_effort=...`.
- Include goal, relevant paths/skills, constraints, file ownership, validation, and completion evidence. Give independent reviewers the contract and diff without the implementer's conclusions.
- Escalate when evidence shows the task exceeds its route; give a concrete reason. Reserve `xhigh`/`max` for unresolved difficult reasoning. Check advertised model/effort support; report unavailable overrides rather than silently inheriting or bypassing permissions.
- Parallelize independent reads; give each writer exclusive files or an isolated worktree.

# Git workflow and code review

Use `Appz4Fun/newznab-tmux` wherever linked instructions use this fork’s former owner.
The workflow below supersedes older guidance to ignore lower priorities. Both reviews apply.

A human prompt or goal authorizes agents to commit task changes, push a feature branch, open a PR, and squash-merge it into `main`, the default branch, in `Appz4Fun/newznab-tmux` after all review gates pass. `master` is kept only for the PHP history: never base work on it or target it. Follow [.ai/rules/git-workflow.md](.ai/rules/git-workflow.md). This permission doesn't authorize deployment or production changes. Adding or upgrading dependencies needs no separate approval.

- Before opening a PR, obtain an independent local review with no P0 or P1 findings using Antigravity (via an independent subagent) or Codex (via a Codex subagent or separate command-line process); if local Codex does not work, you can substitute a subagent within whatever harness you are using to do a local review. P2 and lower are non-blocking for the local verdict.
- After opening the PR, obtain Codex review (request `@codex review` if needed). Use Antigravity as an independent fallback under step 8. For P0 and P1 findings, address and reply to each finding, resolve its review thread, and obtain another review after fixes or an explanation that a finding doesn't apply.
- Merge only after the reviewer (Antigravity or Codex) gives an explicit approval or go-ahead for the current PR head with no unresolved P0 or P1 findings and required checks pass. Every change after a review requires a fresh review with no P0 or P1 findings.
- If the GitHub Codex app reports exhausted review credits, use a fresh independent local review of the current PR head via Antigravity or Codex (`gpt-6.1-sol` or a stronger model, `high` effort, and normal speed), or substitute a subagent within whatever harness you are using if local Codex does not work. Record the review and commit hash in the PR.
- Feature pull requests target `main`. Moving production from the PHP stack on `master` to `main` needs xbmc4lyfe's explicit go-ahead ([rust/CUTOVER.md](rust/CUTOVER.md)). Upstream synchronization with `NNTmux/newznab-tmux` uses a merge commit and a separate request.

## Code Review Rules

- Review the complete PR diff against its destination branch. Report actionable P0 and P1 findings and identify the reviewed head commit hash; P2 and lower are non-blocking. An exit code alone isn't approval.
- Check the review gates, macOS/Linux platform policy, and [performance requirements](.ai/rules/rust-performance.md) when they apply. Approve once the current revision has no unresolved P0 or P1 findings.

Give a triggering input, affected path, impact and missing test for each finding.

- In `rust/crates/ingest/src/store.rs`, check duplicate parts, crossposts, deadlock retries and
  concurrent deletion. Flag inflated part counts or bytes, IDs used after rollback and cleanup
  before commit. Verify the real handler against MariaDB with independent connections.
- Compare API XML and JSON against golden responses. Trace authentication, quotas and cache
  keys across users. Verify `/getnzb` hides unidentifiable releases (`passwordstatus = 3`) for
  single and batch requests. Check RSS escaping and stable ordering through pagination.
- In `search`, keep `releases_rt.passwordstatus` and `haspreview` signed (`bigint`). Flag filters
  applied after limits, stale results after deletion and sync cursors advanced past failed writes.
- Check migration ordering, worker drain on SIGTERM and verification barriers during failure
  recovery. Flag changes that bypass the deploy lock, recreate data services unexpectedly or
  weaken same-repository and trusted-contributor checks on self-hosted runners.
- Require the affected workspace's tests to run. Flag skipped database coverage, live provider
  calls in tests, changes to generated baselines and performance claims without paired evidence.

# NNTmux agent guide

NNTmux is an all-Rust Usenet indexer on this branch, with no PHP. One image holds `nntmux-web`, `nntmux-worker <role>` and `nntmux-ctl`. Read [rust/WORKSTREAMS.md](rust/WORKSTREAMS.md) for how the rewrite is organised and its rules, and [rust/CUTOVER.md](rust/CUTOVER.md) for the cutover. The PHP lives only at the `php-final` tag. Load a project skill below when its domain applies.

Within `rust/crates/`, `web` combines HTTP routers, `worker` dispatches roles and `ctl` owns
operator commands. Stay in your assigned crates. Append numbered migrations in `rust/migrations/`
and register them in `rust/crates/db/src/migrate.rs`. Never edit an applied migration, including
the generated schema and seed baselines.

## Before planning or editing

- Start every new implementation, fix, or feature in an isolated Git worktree on a new `codex/` branch that does not exist on the remote (workstreams use `codex/rn-<workstream>-<topic>`). Never develop on a shared checkout, `main` or `master`.
- Fetch the latest `main` from `Appz4Fun/newznab-tmux`, verify the remote URL, and base the branch on the fetched commit. Not `NNTmux/newznab-tmux`.
- While working, fetch and integrate newer base commits every 30-60 minutes and at the start of a resumed session. Do it again before the first local review and before creating the PR. Preserve unrelated and uncommitted work; never reset or discard it. After a merge, fetch again before the next task's branch.
- Read [.ai/rules/index.md](.ai/rules/index.md), every rule matching the target paths, and search `.ai/rules` for task keywords. Record durable shared rules there, not in personal memory.
- Follow sibling conventions and reuse existing components. Agents may add dependencies without asking; new base directories need user approval. Create documentation only when requested. Keep replies concise.

## Commands and verification

Use just, Python 3, Docker Compose for test services, and Node.js with npm for Vite. Run
`rustup toolchain install` in each affected Rust workspace. Post-processing tests can require
ffmpeg, mediainfo, unrar and 7z. Run just recipes from the root.

- Use macOS or Linux; no Windows hosts or WSL. Run host tools by default; use `just docker ...` only for stack lifecycle or an explicit containerized request. See [.ai/rules/command-execution.md](.ai/rules/command-execution.md).
- Set `CARGO_BUILD_JOBS=4` (the recipes default to it). The Mac is shared by every worktree: test your crate with `just test -p <crate>` while working, and run the whole workspace only before a PR.
- `just check` runs `cargo fmt --all --check`, `cargo clippy --workspace --all-targets --locked -- -D warnings` and `python3 rust/porting/check.py`. `just test` starts `rust/compose.test.yml` (MariaDB, Redis, Manticore) and runs `cargo test --locked`. Run `just frontend` after changes under `rust/frontend`.
- Behavior changes need a test through the real handler or role. Pure logic uses golden fixtures, database logic uses `nntmux_testkit::TestDb`, HTTP clients use `wiremock`. Mark a ledger entry in `rust/porting/ledger/` as `ported` in the PR that ports it.
- Rust only: no `extern "C"`, `#[no_mangle]`, `cdylib`, or shelling out to PHP. `unsafe` stays denied except SIMD in `yenc`, each with a `// SAFETY:` comment.
- Stage task files by explicit path. Exclude temporary files and unrelated changes. Commit limits are a 200-character subject and 72-character body.
- Add each new or renamed environment variable, with a default and a short comment, to `docker/config/app.env.example` (or `docker/.env.example` for Compose settings). Read it through `nntmux_core::Config`.

Keep credentials, internal endpoints, personal paths and raw provider data out of fixtures,
logs, commits and GitHub posts. Mock external calls. Database tests can skip without
`TEST_DATABASE_URL`. Check they ran and isolate Redis keys and Manticore tables per fixture.

- For Rust changes run `just check` and `just test` before the PR. For documentation alone,
  proofread the full diff, verify links, commands and consistency with the project rules.
- `rust/indexer/` is a separate workspace. Run its CI commands there for indexer changes:
  `cargo fmt --all -- --check`, `cargo clippy --locked --workspace --all-targets -- -D warnings`,
  `cargo test --locked --workspace` and `cargo build --locked --release -p indexer`.
- The porting restrictions above apply to the Rust rewrite. The separate existing library at
  `docker/app/nzb-yenc-ffi/` has formatting, feature tests and Clippy checks in
  `.github/workflows/rust-clippy.yml`. Preserve these checks and the Benchmark Pages workflow.

## Performance

Hot-path changes need benchmark evidence and must not regress common paths or p99. Follow [.ai/rules/rust-performance.md](.ai/rules/rust-performance.md): frozen commits and inputs, paired randomized `--release` runs, raw results kept, and a 1.5x gain on common paths and p99 for changes made for speed.

## Standing authorization for project session coordination

- The user explicitly authorizes agents to send deployment handoffs, status messages, and related coordination messages to other sessions associated with this repository/folder without asking again.
- Identify the deployment owner using the session's title, project association, and recent context. Names such as "Redeploy on upstream master changes" and "Deployment manager" are examples, not required exact matches.
- If a recipient identifies another session as the deployment owner or an appropriate contact, agents may follow that referral and message that session or any other session associated with this repository/folder without renewed confirmation.
- This standing authorization covers session messages only. It does not itself authorize deployment, restarts, processing jobs, other production changes, or external communications. Preserve the single deployment owner and all deployment guards.

## Shared runtime and deployment

- Feature sessions never deploy, restart, or build for the shared stack. Only the deployment owner runs `just deploy`. Treat production monitoring as read-only unless the user authorizes a specific operational change; don't launch jobs, change NNTP or concurrency settings, restart, or deploy while observing.
- One image (`APP_IMAGE`, default `nntmux/rust:local`) runs every service in `docker/docker-compose.yml`. `just deploy` runs `docker/bin/deploy`. It needs `DEPLOY_BY` (in `docker/.env`, or `just deploy DEPLOY_BY=<session name>`).
- The deploy takes a lock directory (`DEPLOY_LOCK_DIR`, default `docker/.deploy.lock`; exit 75 if held). The checkout must be on `DEPLOY_GIT_BRANCH` (default `main`) with no commits missing from `DEPLOY_GIT_REMOTE`; it is fast-forwarded. `DEPLOY_SYNC_REMOTE=0` skips this for offline tests only.
- Before changing anything it pins the Compose project (`.deploy.project`) and Docker daemon (`.deploy.daemon`), refuses daemon-selecting options in `DC`, running containers of services the Compose file no longer defines, `$` interpolation in `docker/config/app.env`, override hazards (`build`, `service:`/`container:` namespaces, `volumes_from`, `depends_on` restart, app services without health checks, extra replicas, app DB settings differing from `migrate`'s, data services depending on app services), targets outside the active profiles, and a changed Compose definition, image, mounted config, `configs`/`secrets` content or storage identity on a data service (unless `DEPLOY_RECREATE_DATA=1`, which recreates it first, in a planned window). Data services are `DEPLOY_DATA_SERVICES` plus override services not running the app image unless labelled `nntmux.deploy.stateless: "true"`. It then builds the image while the old stack runs. When a migration is pending (`nntmux-ctl migrate --pending`), a data service is recreated or a missing data service must start, it first stops every running app service (each drains) and holds `nntmux-ctl verify barrier`, which pauses verification workers on every host until the rollout is healthy; after a failure both stay in place (`.deploy.stopped`, `.deploy.barrier-owed`) for the next deploy to adopt. Images are never pulled mid-rollout (`--pull never`). It runs `migrate` on its own, before any app service is recreated, and then runs `docker compose up -d --wait` (timeout `DEPLOY_HEALTH_TIMEOUT`, 600 s). Changed services, and services whose mounted config changed since the last healthy deploy, are recreated; the rest are left alone. It fails unless every running app container runs the built image, and releases the barrier only once every app service reports `healthy`.
- Workers drain on SIGTERM: they stop claiming work, finish in-flight units and exit within `stop_grace_period` (30 s `web`, 120 s default, 1920 s `fingerprint`, `verify` and `postprocess`). Long jobs can delay a rollout. There are no PHP-era stamps or batching delays; the only barrier is the verification one above.
- `just deploy-plan` (or `DRY_RUN=1 just deploy`) prints the plan without building or changing anything. `just deploy <service>` rolls out named services. Each real attempt writes a `started` line and a matching `finished rc=<n>` line to `DEPLOY_LOG` (default `docker/.deploy.log`); that file is the deployment history. Don't remove a lock for a live deploy; inspect the log first. Don't retry an unresolved failure or bypass the lock.
- A fetch, checkout update or image build alone isn't a deployment. Before reporting success, check that every service is healthy (`just docker ps`), that the running image's `org.opencontainers.image.revision` label matches `docker/bin/source-revision` on the merged commit (the newest commit that changed the image's sources), that `DEPLOY_LOG` has `finished rc=0`, and that processing is moving. Healthy preexisting containers or a successful SSH command prove nothing.
- Stack recipes: `just docker help`. Admin commands run in a one-off container: `just docker ctl cmd="search inspect"`. Run `just docker backup` before a risky change (bundled MariaDB only).
- The cutover from PHP follows [rust/CUTOVER.md](rust/CUTOVER.md) step by step, only with xbmc4lyfe's go-ahead.

### Split production stack

- The deployment owner must confirm the current application and external database hosts, runtime
  directory, Compose project and Docker context from private operational records before acting.
  Never reuse retired host settings. Verify the daemon socket and tool paths for noninteractive
  shells. Use just 1.43 or newer on the deployment host.
- After merging a reviewed PR, send the deployment-owner chat the PR URL, merged commit and validation results. It coordinates the next rollout; feature chats must not start a competing build, deploy or polling loop. Respect any maintenance or live-observation hold.
- Use absolute paths in `docker/.env` because it does not expand `~`. Set `DEPLOY_BY`, `COMPOSE_FILE`
  (base plus the current cutover override), `DC` (with the persistent project directory),
  `DEPLOY_LOCK_DIR` and `DEPLOY_LOG` there. Keep one lock and one log. A new clone must not
  create a second guard or history.
- When running from a separate candidate checkout, link its `docker/.env` and `docker/config/app.env` to the runtime's files and check both links resolve. Keep secrets out of commits and image layers. Compare every tracked bind-mounted config (Caddy, Redis, Manticore, Prometheus, Grafana) with the reviewed candidate before rollout; if they differ, stop until the owner reconciles them.
- Fetch and integrate the base branch before freezing each candidate. Reuse the Docker layer cache (no prune, no `--no-cache` for routine updates). Keep `COMPOSE_FILE`, `DC` and the Docker context the same across build, deploy and health checks.

## Project skills

- Read applicable skills before starting work. `.ai/skills/` owns the sources; relative links in `.agents/skills/` and `.claude/skills/` provide native discovery.
- Performance, ingestion/storage concurrency, release admission/reset, NZB sufficiency, or cleanup correctness: `.ai/skills/performance-validation/SKILL.md`.
- Production monitoring, queue diagnosis, or deployment coordination: `.ai/skills/production-operations/SKILL.md`.
- Architecture, roles, API/config, testing, Manticore, or frontend work: `.ai/skills/nntmux-development/SKILL.md`.

## Development Workflow and Definition of Done

Apply the Appz4Fun lifecycle to every repository change, including docs, dependencies, fixes,
features, refactors and performance work. Respect explicit narrower scope such as local-only,
review-only, no merge or no deployment. Within authorization own delivery end to end. Decide
routine matters independently and continue through waits, corrections and verification.

1. **Claim before implementation.** Search GitHub issues, existing work, branches and PRs.
   Coordinate with the current owner and avoid duplication. Reuse an appropriate issue or create
   one with a meaningful title, problem, expected behavior, acceptance criteria and reproduction
   steps for bugs where applicable. Comment that you are working on it. Claim only the current
   queue item and reference it throughout delivery.
2. **Start current.** Inspect `git status`, preserve all unrelated and uncommitted work, fetch
   origin and create a dedicated branch following repository naming conventions from the latest
   `origin/main`. Isolate concurrent or unrelated work in a separate worktree. Never interfere
   with another contributor's branch or push development changes directly to main.
3. **Plan and implement.** Check acceptance criteria against the implementation, tests, downstream
   dependencies and compatibility risks. For complex work plan implementation and validation first.
   Fix the root cause. Follow existing architecture and conventions with straightforward, maintainable
   production code. Avoid unrelated refactors and unnecessary dependencies. Preserve compatibility
   unless a break is explicitly authorized. Handle edge cases and failures, preserve observability,
   privacy, security and data integrity, update affected docs and examples within scope and remove debug code.
4. **Validate locally.** Run applicable formatting, lint, static and type checks, builds, unit,
   integration, end-to-end, regression, coverage, platform and performance checks above or in the
   affected component. Add or update tests. For bugs reproduce and show the regression test failing
   before the fix where practical, then passing. Test features with normal, invalid, boundary and
   failure inputs and existing integrations. For performance compare baseline and candidate with
   equivalent hardware and inputs, measure improvement and check correctness and resource use.
   Investigate unexpected failures, distinguish pre-existing problems, fix regressions and rerun
   affected checks. Report skipped, unavailable and failed checks accurately.
5. **Self-review before committing.** Read the entire diff against acceptance criteria. Check for
   unintended behavior, unrelated files, sensitive data, generated artifacts and missing tests or
   documentation. Run `git diff --check` and correct issues. Stage only task changes.
6. **Commit and publish.** Use descriptive messages following repository conventions.
   Respect the commit limits above. Record the reviewed base and head hashes. Complete the
   independent local review above before opening the PR, even for docs. Require an explicit
   go-ahead on the committed head. Repeat local review after changes. Push to GitHub and
   verify the remote commits and head. Never overwrite anyone else's work.
7. **Open a focused PR to main.** Use a descriptive title and link the issue. Explain the problem,
   implementation, architectural decisions, validation, compatibility and remaining risks. Include
   measurements for performance work and screenshots or demos for visual changes.
8. **Obtain independent review.** Request Codex review on the published head unless automatic or
   existing review already covers it or is running. Avoid duplicate requests. Run review and CI
   concurrently when practical. Wait for completed review and verify the exact SHA. Self-review,
   timeouts and silence never count. Only if Codex is demonstrably unavailable, malfunctioning or
   out of tokens, use an independent cleanroom reviewer in a fresh context. Give them the original
   issue and criteria. Have them read applicable instructions, inspect the full changes, surrounding
   code and tests, independently assess correctness and regressions and report actionable findings
   without the implementer's conclusions. Apply the project fallback rules above. Record
   the reason, reviewer, model, effort, speed, base and head hashes and full result in the PR.
9. **Address every human and automated comment.** Investigate each. Fix valid findings, add
   regression coverage where applicable, revalidate, commit and push, then reply directly explaining
   the fix. Verify disputed behavior and reply with supporting evidence. Recheck P0/P1 rebuttals
   with the reviewer. Resolve each thread only after addressing it.
   Acknowledge general comments even when GitHub offers no resolution control.
   After each push verify the remote head, obtain fresh independent review and repeat until the
   latest revision is reviewed, all findings addressed, all comments answered and all threads resolved.
10. **Require green CI/CD.** Monitor every applicable check to successful completion. Read actual
    failure logs, investigate flakiness instead of blind retries, fix causes, revalidate and push
    corrections through review. Resume after monitoring timeouts. Never weaken tests, skip required
    checks or bypass protections or approvals.
11. **Recheck immediately before merge.** Fetch origin, verify the branch includes latest main
    and check for conflicts. If main moved, update the branch, resolve conflicts carefully, rerun
    affected local checks and repeat publication, both reviews and CI. Repeat if another PR
    lands first. Confirm the current head is the reviewed and validated SHA, all feedback is handled,
    checks are green, required approvals and protections are satisfied and the PR is mergeable.
12. **Squash through GitHub.** Use server-side Squash and merge into main via GitHub UI, API or CLI
    with a meaningful title and description. Never squash locally, push a local merge to main or
    use administrative overrides. Confirm GitHub reports the PR merged.
13. **Verify delivery.** Record the squash SHA, fetch remote main and verify the commit, GitHub
    signature and expected content there. Monitor applicable post-merge workflows through success.
    Send the verified handoff described under Shared runtime and deployment.
    Investigate and address failures through this workflow. Do not initiate extra deployments
    outside scope or claim deployment without verifying it.
14. **Close the issue.** Even after automatic closure, comment on the original issue with the
    change, cause where relevant, how it works, validation results, behavior or performance impact,
    PR link, squash SHA and follow-ups. Close it after verification and confirm closed status.

### Definition of Done

Check every applicable item before declaring delivery complete.

- [ ] Issue identified and claimed by comment. Dedicated branch started from current main.
- [ ] Implementation and acceptance criteria complete. Tests and docs updated as needed.
- [ ] Local validation passed and entire diff self-reviewed. Commits pushed and PR linked.
- [ ] Latest head independently reviewed. Findings addressed, comments answered and threads resolved.
- [ ] Latest main included, CI/CD green, protections and required approvals satisfied.
- [ ] GitHub squash merged, SHA and changes verified on remote main and post-merge checks passed.
- [ ] Completion posted and issue confirmed closed.
- [ ] Final report delivered with issue and PR URLs, changes, tests and results, independent review
      outcome, findings and resolutions, CI/CD status, squash SHA, merge verification, issue status
      and remaining limitations or follow-ups.

If genuinely blocked, report completed work, the blocker, attempts, remaining work and required
intervention. Keep ownership through routine waits and never report incomplete work as done.
