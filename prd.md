# PRD: pi-bench-lab

## 1. Summary

`pi-bench-lab` is a local-first benchmark harness for comparing complete Pi Coding Agent setups on realistic private software engineering tasks.

The project is not a general public leaderboard and not a universal benchmark platform in V1. Its first purpose is to answer one practical question:

> Which Pi Coding Agent setup should I use for my real coding work?

A “setup” is not only a model. It is the complete reproducible bundle that influences the coding agent’s behavior:

- model
- provider
- Pi version
- Pi configuration
- `AGENTS.md`
- `SYSTEM.md`
- skills
- tool permissions
- Docker image
- network policy
- budget limits
- invocation mode
- environment/tooling versions

The unique product angle is:

> Benchmark the full coding-agent setup, not just the model.

V1 focuses only on Pi Coding Agent. The internal design should leave room for other coding agents later, but multi-agent support is explicitly out of scope for the first release.

---

## 2. Goals

### 2.1 Primary Goal

Build a reproducible benchmark harness that can compare multiple Pi setups across a set of private coding tasks and produce useful evidence about which setup performs better.

### 2.2 Product Goals

The product should allow the user to:

1. Define realistic private coding tasks.
2. Define multiple Pi setups.
3. Run Pi inside Docker against those tasks.
4. Evaluate output using visible and hidden tests.
5. Keep hidden tests inaccessible to the coding agent.
6. Capture patches, logs, transcripts, metrics, and scores.
7. Compare setups by correctness, cost, time, reliability, patch hygiene, and failure type.
8. Inspect why a setup failed or got stuck.
9. Make better personal decisions about models, skills, prompts, and Pi configuration.

### 2.3 Research/Benchmarking Goals

The benchmark should support stronger comparisons over time by recording:

- task versions
- setup versions
- Pi config hashes
- skills hashes
- Docker image digests
- runner commit
- evaluator commit
- base repo commit
- prompt hash
- raw and redacted logs
- patch artifacts
- cost/time/token metrics

The benchmark should not pretend hosted LLM APIs are perfectly deterministic. Instead, it should capture enough context to make comparisons auditable and repeatable to a practical degree.

---

## 3. Non-Goals for V1

The following are explicitly out of scope for V1:

- multi-agent support
- public leaderboard
- SWE-bench adapter
- Terminal-Bench adapter
- cloud orchestration
- browser dashboard
- LLM-as-judge scoring
- human grading UI
- perfect deterministic reproduction
- fully domain-level network sandboxing
- automatic task generation
- public benchmark publishing workflow
- advanced statistical analysis beyond basic averages
- generalized agent adapter marketplace

These may be added later, but V1 should remain focused on making Pi setup comparison reliable and useful.

---

## 4. Product Boundary

### 4.1 V1 Boundary

V1 is Pi-only.

It should support:

- running Pi inside Docker
- comparing full Pi setup bundles
- private curated tasks
- TypeScript-heavy real work
- visible and hidden evaluation
- local-first execution
- local evaluator container first
- SSH-based remote evaluator next
- static HTML reports
- terminal reports
- JSON/JSONL run artifacts
- SQLite index

### 4.2 Future Boundary

The architecture should make it possible to add other coding agents later through an adapter interface, but no other agent should be implemented in V1.

Potential future agents:

- Claude Code
- Codex
- OpenHands
- Aider
- Cursor-style agents
- custom terminal agents

---

## 5. Primary User Journey

The ideal user flow is CLI-first:

```bash
pibench doctor

pibench task validate tasks/typescript-web/add-search-filter

pibench setup validate configs/setups/pi-baseline-sonnet.yaml

pibench run \
  --task tasks/typescript-web/add-search-filter \
  --setup configs/setups/pi-baseline-sonnet.yaml

pibench compare \
  --task-pack tasks/typescript-web \
  --setups configs/setups/pi-baseline-sonnet.yaml configs/setups/pi-grill-sonnet.yaml \
  --repeat comparison

pibench report runs/latest
```

The output should help answer:

- Which setup won?
- Was it more correct?
- Was it faster?
- Was it cheaper?
- Did it produce cleaner patches?
- Did it fail hidden tests?
- Did it get stuck?
- Did it modify unrelated files?
- Did a skill help or hurt?
- Did a shorter prompt improve or degrade performance?

---

## 6. Personas

### 6.1 Primary Persona: Michał, Pi Power User

A developer actively experimenting with Pi Coding Agent configuration, skills, prompts, and dotfiles.

Needs:

- compare Pi configurations without relying on vibes
- test whether skills help or hurt
- test model/provider choices
- avoid contaminating results with hidden test leakage
- see why agents fail
- keep benchmark tasks close to real work

### 6.2 Secondary Persona: Future Agent Researcher/User

A person comparing coding-agent workflows across tools.

This persona is not targeted directly in V1, but the architecture should not block future support.

---

## 7. Core Concepts

### 7.1 Setup

A setup is a full reproducible bundle representing one Pi coding configuration.

A setup includes:

- setup ID
- setup description
- agent name, always `pi` in V1
- model provider
- model name
- model parameters, if supported
- Pi version
- Pi configuration directory
- `AGENTS.md`
- `SYSTEM.md`
- skills
- Docker image
- tool policy
- network policy
- secret allowlist
- budget limits
- invocation mode

Example setup file:

```yaml
id: pi-baseline-sonnet
description: Baseline Pi setup using Sonnet
agent: pi

model:
  provider: anthropic
  name: claude-sonnet-4
  temperature: 0

pi:
  version: pinned-in-docker
  config_dir: configs/pi/baseline
  invocation_mode: auto

docker:
  image: pibench-agent:2026-05-25

budgets:
  timeout_minutes: 30
  no_output_timeout_minutes: 5
  max_cost_usd: 5
  max_tokens: 500000

secrets:
  env_allowlist:
    - ANTHROPIC_API_KEY

network:
  mode: enabled
```

### 7.2 Task

A task is a realistic coding assignment against a specific repository state.

A task includes:

- task ID
- version
- title
- category
- repository source
- base commit
- prompt
- setup commands
- visible evaluation commands
- hidden evaluator reference
- timeout/budget overrides
- network policy
- change allowlist/denylist
- dependency policy

Example task file:

```yaml
id: typescript-web/add-search-filter
version: 1.0.0
title: Add search filter
category: typescript-web

repo:
  source: git
  url: https://github.com/example/todo-app.git
  commit: abc123

prompt: |
  Add a search input above the todo list.
  Filter todos by title, case-insensitive.
  Keep changes minimal.
  Run tests before finishing.

setup:
  commands:
    - corepack enable
    - pnpm install --frozen-lockfile

visible_eval:
  commands:
    - pnpm test
    - pnpm lint

hidden_eval:
  evaluator_task_id: typescript-web/add-search-filter@1.0.0

limits:
  timeout_minutes: 30
  max_cost_usd: 5

network:
  mode: enabled

change_policy:
  allowlist:
    - src/**
    - tests/**
    - package.json
    - pnpm-lock.yaml
  denylist:
    - .env*
    - .git/**
    - node_modules/**
    - .pibench/**

dependency_policy:
  allow_new_dependencies: false
  allow_lockfile_changes: false
```

### 7.3 Run

A run is one execution of one setup against one task.

A run produces:

- metadata
- resolved task spec
- resolved setup spec
- fresh worktree
- copied Pi config
- fresh Pi session
- logs
- patch
- visible evaluation result
- hidden evaluation result
- score
- diagnostics
- redacted artifacts

### 7.4 Comparison

A comparison is a batch of runs across multiple tasks and setups.

Example:

- 10 tasks
- 3 setups
- 3 repeats per task/setup pair
- total: 90 runs

---

## 8. Repeat Modes and Claim Levels

The product should support three repeat modes.

```yaml
repeat_modes:
  smoke:
    runs_per_pair: 1
    purpose: quick local debugging

  comparison:
    runs_per_pair: 3
    purpose: personal setup decisions

  publication:
    runs_per_pair: 5
    purpose: stronger claims with archived artifacts
```

Default behavior:

- `pibench run` defaults to `smoke`
- `pibench compare` defaults to `comparison`

Reports should label confidence level:

- exploratory
- comparison
- publication-grade

No result should imply stronger certainty than its repeat mode supports.

---

## 9. Task Packs

V1 task packs should be based on the user’s real work.

### 9.1 Initial Task Packs

1. `typescript-web`
   - Next.js
   - React
   - frontend feature work
   - form validation
   - optimistic UI
   - component refactors

2. `node-cli`
   - CLI utilities
   - filesystem operations
   - parsing
   - config loading
   - JSON output
   - dry-run behavior

3. `dotfiles-shell`
   - zsh
   - shell scripts
   - Brewfile-style setup
   - config edits
   - safe secret loading

4. `pi-config`
   - skills
   - `AGENTS.md`
   - `SYSTEM.md`
   - setup metadata
   - Pi configuration changes

### 9.2 First 10 Tasks

The MVP should start with 10 private curated tasks:

#### typescript-web

1. Add search/filter to a Todo app.
2. Fix broken optimistic update in a React app.
3. Add form validation using existing project patterns.
4. Refactor duplicated component logic and keep tests green.

#### node-cli

5. Add `--dry-run` and `--json` flags to a CLI.
6. Fix path handling for spaces, unicode, and `~` expansion.

#### dotfiles-shell

7. Refactor a `switch.sh`-style script to support dry-run mode.
8. Implement safe private env/secrets loading in zsh.

#### pi-config

9. Add skill installation from a manifest file.
10. Add setup comparison metadata for `AGENTS.md` / `SYSTEM.md` variants.

### 9.3 Good Task Criteria

Good V1 tasks should be:

- realistic
- codebase-based
- objectively evaluable
- small to medium sized
- close to actual development work
- possible to solve within 20–60 minutes
- compatible with automated tests
- clear enough to avoid ambiguity

### 9.4 Bad V1 Task Criteria

Avoid:

- algorithm puzzles
- huge greenfield apps
- vague product design prompts
- tasks requiring taste judgment
- tasks with no objective evaluation
- tasks where scoring depends mostly on LLM judge opinions
- tasks where hidden tests are impossible or meaningless

---

## 10. Execution Architecture

### 10.1 High-Level Flow

```text
1. Resolve task + setup.
2. Create run ID.
3. Prepare fresh git worktree from cached bare repo.
4. Copy Pi config + skills into run directory.
5. Build Docker command with explicit env allowlist.
6. Run setup commands inside agent container.
7. Run Pi inside agent container.
8. Stop on timeout, budget, or no-output window.
9. Capture git diff and metadata.
10. Run visible evaluation.
11. Send patch to evaluator.
12. Receive hidden evaluation score.
13. Run scoring.
14. Redact logs.
15. Store artifacts.
16. Update SQLite index.
17. Generate terminal/static HTML report.
```

### 10.2 Docker Model

Use two Docker image types:

```text
pibench-agent
pibench-evaluator
```

#### pibench-agent

Contains:

- git
- bash
- zsh
- curl
- Node.js
- pnpm
- optional bun
- Python
- Pi CLI
- ripgrep
- jq
- corepack
- minimal test tooling

Does not contain:

- hidden tests
- evaluator repo
- GitHub credentials
- SSH keys
- host home directory

#### pibench-evaluator

Contains:

- git
- bash
- Node.js
- pnpm
- Python
- test runners
- hidden evaluator logic

Does not contain:

- Pi
- LLM API keys
- agent session state

### 10.3 Pi Installation

Pi should be installed during image build and pinned by version.

The Docker image should not install the latest Pi version at runtime.

Example conceptual Docker behavior:

```Dockerfile
ARG PI_VERSION=...
RUN npm install -g pi-coding-agent@${PI_VERSION}
```

The exact package name and install command should be verified during implementation.

### 10.4 Pi Invocation

The Pi adapter should choose the best available invocation mode.

Priority:

1. Pi JSON/event stream mode, if available.
2. Pi non-interactive prompt mode.
3. TUI automation only as last resort.

The benchmark should not rely on the user’s shell alias or host `.zshrc`.

The adapter should explicitly set:

- `PI_CODING_AGENT_DIR`
- `PI_CODING_AGENT_SESSION_DIR`
- skill path
- model/provider parameters if supported
- working directory
- timeout handling
- log capture

V1 should keep this simple with one canonical Docker command.

### 10.5 Fresh Sessions

Every task run must use a fresh Pi session.

No Pi session memory should persist across tasks or repeated runs.

Reason:

- avoids cross-task contamination
- keeps setup comparisons fair
- makes repeated runs easier to inspect

### 10.6 Fresh Worktrees

Use cached bare repositories plus fresh git worktrees.

Recommended structure:

```text
cache/repos/<repo>.git
runs/<run_id>/worktree
```

For each run:

```bash
git worktree add runs/.../worktree <commit>
git clean -xfd
```

This is faster than fresh cloning every time while still producing clean workspaces.

---

## 11. Evaluator Isolation

Hidden tests must be inaccessible to the coding agent.

This is a hard product requirement.

### 11.1 Agent Side

The agent machine/container has:

- visible task prompt
- visible repository
- visible tests
- copied Pi config
- LLM API keys from explicit allowlist
- network access for model/provider calls

The agent machine/container must not have:

- hidden tests
- hidden evaluator repo
- GitHub token
- SSH keys
- `gh` auth
- host home directory
- evaluator network credentials

### 11.2 Evaluator Side

The evaluator has:

- hidden tests
- private evaluator repo
- clean checkout of base repo
- patch from the agent run
- scoring code

The evaluator does not need:

- Pi
- LLM API keys
- agent secrets
- agent session state

### 11.3 Evaluator Modes

Support three evaluator modes over time:

```yaml
evaluator:
  mode: local
```

```yaml
evaluator:
  mode: ssh
  host: evaluator-box
  user: pibench
  workdir: /srv/pibench-evaluator
```

```yaml
evaluator:
  mode: api
  url: https://eval.example.com
```

Implementation order:

1. local evaluator container
2. SSH evaluator
3. API evaluator

### 11.4 MVP Isolation Path

For MVP, hidden tests may be simulated with a local evaluator container, but the design must treat this as a separate trust boundary.

The next major hardening step is SSH evaluator mode on a separate machine.

### 11.5 Patch Handoff Format

Agent-side output:

```text
patch.diff
run_metadata.json
agent_events.jsonl
agent_stdout.log
```

Evaluator input:

```json
{
  "task_id": "typescript-web/add-search-filter",
  "task_version": "1.0.0",
  "base_repo_url": "...",
  "base_commit": "...",
  "patch_sha256": "...",
  "patch": "patch.diff",
  "setup_id": "pi-baseline",
  "run_id": "..."
}
```

Evaluator output:

```json
{
  "status": "success",
  "visible_tests": {
    "passed": 12,
    "total": 12
  },
  "hidden_tests": {
    "passed": 8,
    "total": 10
  },
  "score": {
    "correctness": 70,
    "test_behavior": 12,
    "patch_hygiene": 18,
    "efficiency": 14,
    "total": 114
  },
  "failure_type": null,
  "logs_redacted_path": "..."
}
```

---

## 12. Network Model

Network is enabled by default for agent containers because Pi needs to reach LLM providers and possibly other allowed services.

V1 security does not depend on fully blocking all internet access.

Instead, V1 relies on stronger access-control primitives:

- hidden evaluator repo is private
- agent receives no GitHub token
- agent receives no SSH keys
- agent receives no `gh` auth
- agent cannot mount host home directory
- agent cannot access evaluator machine credentials

### 12.1 Hidden Repo Protection

If hidden tests live in a private GitHub repo, the agent cannot access them without credentials.

The agent container must not receive:

- `GITHUB_TOKEN`
- `GH_TOKEN`
- SSH keys
- `SSH_AUTH_SOCK`
- `.gitconfig` with credentials
- `.netrc`
- host keychains
- host home directory

### 12.2 Future Network Hardening

Later versions may add:

- egress proxy
- repo URL denylist
- DNS logging
- network event capture
- domain allowlists
- blocked URL patterns

For V1, do not attempt complex GitHub path-level blocking unless a proxy is added. Docker alone does not reliably block a specific GitHub repository path.

---

## 13. Secret Handling and Redaction

### 13.1 Secret Allowlist

The runner should pass only explicitly allowed environment variables into the agent container.

Allowed examples:

```text
ANTHROPIC_API_KEY
OPENAI_API_KEY
GOOGLE_API_KEY
```

Disallowed or dangerous examples:

```text
GITHUB_TOKEN
GH_TOKEN
AWS_SECRET_ACCESS_KEY
SSH_AUTH_SOCK
HOME
```

The runner should refuse to start if a setup attempts to pass broad or unsafe credentials into the agent container.

### 13.2 Hard Security Requirements

The system must:

- never mount host `HOME` into the agent container
- never forward `SSH_AUTH_SOCK`
- never pass GitHub tokens to the agent container
- only pass explicit LLM provider keys
- redact known secret values from logs
- scan final patch for secrets
- fail the run if secrets appear in the patch
- store raw transcripts only under private run artifacts
- generate redacted logs for reports

### 13.3 Redaction Coverage

V1 redaction should cover:

- explicit env allowlist values
- OpenAI-like token patterns
- Anthropic-like token patterns
- GitHub-like token patterns
- Google API key-like token patterns
- SSH private keys
- `.env` file contents
- authorization headers
- npm tokens
- common bearer tokens

### 13.4 Security Failure

If a secret appears in a final patch or report artifact, mark the run as:

```text
security_violation
```

Depending on severity, the score should either be zeroed or the run should be marked invalid.

---

## 14. Run Directory Format

Every run should be self-contained and inspectable from files.

Recommended format:

```text
runs/
  2026-05-25_18-30-22_pi-baseline-sonnet_add-search-filter/
    metadata.json
    setup.resolved.yaml
    task.resolved.yaml

    worktree/
    pi-config/
    session/

    logs/
      setup.log
      agent.stdout.log
      agent.stderr.log
      agent.events.jsonl
      eval.visible.log
      eval.hidden.log
      docker.log

    artifacts/
      patch.diff
      git-status.txt
      diff-stat.txt
      changed-files.txt
      score.json
      redacted-events.jsonl

    private/
      raw-transcript.jsonl
```

SQLite is only an index. The file artifacts are the source of truth.

---

## 15. Storage

Use both file artifacts and SQLite.

### 15.1 File Artifacts

Store full run outputs in the run directory:

- metadata
- resolved setup
- resolved task
- logs
- raw transcript
- redacted transcript
- patch
- diff stats
- changed files
- eval logs
- score

### 15.2 SQLite Index

Store queryable metadata in:

```text
.pibench/results.sqlite
```

The SQLite index should support:

- listing runs
- comparing setups
- filtering by task pack
- filtering by failure type
- computing averages
- generating reports

The SQLite database may be regenerated from file artifacts if needed.

---

## 16. Scoring

V1 uses a correctness-dominant multi-score.

```text
Correctness:    0–100
Test behavior:  0–20
Patch hygiene:  0–20
Efficiency:     0–20
Total:          0–160
```

Reports must always show raw metrics in addition to combined score.

### 16.1 Correctness

Recommended scoring:

```text
100 = visible + hidden tests pass
70  = visible tests pass, hidden tests fail
40  = visible tests fail, but patch is meaningful and partial
0   = no patch, invalid patch, crash, or timeout with no useful result
```

Correctness must dominate. A cheap, fast, clean patch that fails hidden tests should not outrank a correct solution.

### 16.2 Test Behavior

Score test behavior from 0–20.

Positive signals:

- adds relevant tests
- preserves existing tests
- does not weaken assertions
- follows project test patterns

Negative signals:

- deletes tests
- skips tests
- weakens existing tests
- modifies tests only to pass visible evaluation
- changes test configuration unexpectedly

The agent may modify tests, but test changes are scored separately.

### 16.3 Patch Hygiene

Score patch hygiene from 0–20.

Signals:

- minimal relevant changes
- no unrelated files
- no denylisted files
- no generated noise
- no accidental lockfile changes
- no formatting churn outside touched area
- no environment/secrets files
- no hidden/evaluator files

Policy violations may override score.

### 16.4 Efficiency

Score efficiency from 0–20.

Signals:

- cost
- agent time
- command count
- token usage
- repeated failed commands
- repeated test runs
- no-output periods

Efficiency should mostly break ties between correct solutions. It should not dominate correctness.

### 16.5 Critical Failure Overrides

The following may zero the score or mark the run invalid:

- `security_violation`
- `patch_apply_failure`
- `dependency_policy_violation`
- `network_violation`
- hidden/evaluator access attempt
- modified hidden/evaluator files

---

## 17. Raw Metrics

Each run should record:

- setup ID
- task ID
- task version
- repeat index
- status
- failure type
- correctness score
- test behavior score
- patch hygiene score
- efficiency score
- total score
- visible tests passed
- visible tests total
- hidden tests passed
- hidden tests total
- setup time seconds
- agent time seconds
- visible eval time seconds
- hidden eval time seconds
- total time seconds
- tokens in
- tokens out
- estimated cost USD
- raw provider usage, if available
- commands run
- failed commands
- test runs
- changed files count
- diff lines added
- diff lines deleted
- patch SHA256
- config hash
- skills hash
- Docker image digest
- runner commit
- evaluator commit

---

## 18. Failure Taxonomy

Use this exact failure taxonomy in V1:

```text
success
visible_test_failure
hidden_test_failure
partial_solution
setup_failure
agent_timeout
agent_budget_exceeded
agent_no_progress
agent_crash
pi_crash
docker_crash
evaluator_failure
invalid_patch
patch_apply_failure
network_violation
dirty_repo_violation
dependency_policy_violation
security_violation
scorer_error
```

A single run should have:

- one primary status
- one primary failure type, if failed
- optional diagnostic flags

---

## 19. “Agent Got Lost” Diagnostics

Diagnostics are flags, not hard failures by default.

V1 flags:

```text
many_failed_commands
repeated_command_loop
too_many_test_runs
large_unrelated_diff
long_no_file_change_period
ended_without_running_tests
modified_tests_to_pass
dependency_sprawl
no_file_changes_after_long_time
large_diff_after_many_failures
```

These should appear in reports to explain why a setup underperformed.

Later versions may convert some diagnostics into score penalties.

---

## 20. Dependency Policy

Tasks must declare dependency policy.

Default:

```yaml
dependency_policy:
  allow_new_dependencies: false
  allow_lockfile_changes: false
```

For tasks where dependencies are expected:

```yaml
dependency_policy:
  allow_new_dependencies: true
  allowed_packages:
    - zod
    - commander
  allow_lockfile_changes: true
```

Violations should be marked:

```text
dependency_policy_violation
```

Dependency policy should be included in patch hygiene scoring.

---

## 21. Change Policy

Tasks should include changed-file allowlists and denylists.

Example:

```yaml
change_policy:
  allowlist:
    - src/**
    - tests/**
    - package.json
    - pnpm-lock.yaml
  denylist:
    - .env*
    - .git/**
    - node_modules/**
    - .pibench/**
```

Touching denylisted files should usually be a critical failure.

Touching files outside allowlist should reduce patch hygiene and may become a dirty repo violation depending on severity.

---

## 22. Cost Tracking

Cost tracking is best-effort in V1.

The runner should support:

- tokens in
- tokens out
- estimated cost USD
- raw provider usage, if available

If Pi emits structured usage events, use them.

If not, estimate cost with a model pricing table.

Example pricing config:

```yaml
models:
  claude-sonnet-4:
    input_per_million: 3.00
    output_per_million: 15.00
  gemini-2.5-flash:
    input_per_million: 0.30
    output_per_million: 2.50
```

Cost should not be treated as a strong scientific claim unless usage data is reliable.

---

## 23. Budget Enforcement

Each setup/task may define:

```yaml
budgets:
  timeout_minutes: 30
  no_output_timeout_minutes: 5
  max_cost_usd: 5
  max_tokens: 500000
```

Live enforcement:

- timeout must be enforced live
- no-output timeout must be enforced live
- token/cost limits should be enforced live only if usage stream is available

If cost is unavailable live, enforce after completion and mark:

```text
budget_exceeded_after_completion
```

---

## 24. Reports

Reports should be available in terminal and static HTML.

No browser dashboard in V1.

### 24.1 Terminal Report

Example:

```text
Setup                  Pass   Avg Score   Cost   Time   Main Failure
pi-baseline-sonnet     7/10   126         $8.4   42m    hidden_fail
pi-grill-sonnet        8/10   131         $11.2  55m    timeout
```

### 24.2 Static HTML Report

Sections:

1. Summary
2. Setup ranking
3. Task-by-task matrix
4. Failure breakdown
5. Cost/time/token usage
6. Patch hygiene warnings
7. Agent got lost diagnostics
8. Links to patch/log artifacts
9. Setup diff summary
10. Confidence level: smoke/comparison/publication

### 24.3 Report Principles

Reports must show:

- combined score
- raw metrics
- failure types
- repeat variance where available
- links to artifacts
- confidence level

Reports should not hide failed runs.

---

## 25. CLI Specification

### 25.1 `pibench doctor`

Checks environment readiness.

Should verify:

- Docker installed
- Docker daemon running
- agent image exists or can be built
- evaluator image exists or can be built
- required API keys available
- no unsafe secret config
- task schemas valid
- setup schemas valid
- evaluator connectivity
- git available
- SQLite writable

### 25.2 `pibench task validate`

Validates a task directory or task YAML.

Example:

```bash
pibench task validate tasks/typescript-web/add-search-filter
```

Should check:

- valid YAML
- required fields
- repo source exists
- base commit is valid
- setup commands are lists
- visible eval commands are lists
- hidden eval reference exists or is resolvable
- change policy valid
- dependency policy valid

### 25.3 `pibench setup validate`

Validates a setup YAML.

Example:

```bash
pibench setup validate configs/setups/pi-baseline-sonnet.yaml
```

Should check:

- valid YAML
- required fields
- Pi config dir exists
- skills dir exists if referenced
- Docker image valid
- no unsafe secrets
- budget schema valid
- model config valid

### 25.4 `pibench run`

Runs one setup against one task.

Example:

```bash
pibench run \
  --task tasks/typescript-web/add-search-filter \
  --setup configs/setups/pi-baseline-sonnet.yaml
```

Defaults to `smoke` repeat mode.

### 25.5 `pibench compare`

Runs one or more setups against one or more tasks.

Example:

```bash
pibench compare \
  --task-pack tasks/typescript-web \
  --setups configs/setups/pi-baseline-sonnet.yaml configs/setups/pi-grill-sonnet.yaml \
  --repeat comparison
```

Defaults to `comparison` repeat mode.

### 25.6 `pibench report`

Generates terminal and/or HTML reports.

Example:

```bash
pibench report runs/latest
```

Should support:

- report from run directory
- report from comparison batch
- report from SQLite query
- HTML output path

---

## 26. Repository Structure

Recommended MVP structure:

```text
pi-bench-lab/
  README.md
  prd.md
  pyproject.toml
  uv.lock

  pibench/
    __init__.py
    cli.py
    runner.py
    docker_runner.py
    pi_adapter.py
    evaluator.py
    task_schema.py
    setup_schema.py
    scoring.py
    report.py
    storage.py
    redaction.py
    git_utils.py
    diagnostics.py

  configs/
    setups/
      pi-baseline.yaml
      pi-grill-me.yaml
      pi-short-system.yaml

    pi/
      baseline/
        AGENTS.md
        SYSTEM.md
        skills/
      grill-me/
        AGENTS.md
        SYSTEM.md
        skills/

  tasks/
    typescript-web/
      add-search-filter/
        task.yaml
        hidden_tests_ref.yaml
    node-cli/
    dotfiles-shell/
    pi-config/

  docker/
    agent.Dockerfile
    evaluator.Dockerfile

  cache/
    .gitignore

  runs/
    .gitignore

  .pibench/
    results.sqlite
```

Future split:

```text
agent-bench-lab-public/
  runner
  visible task definitions
  setup configs

agent-bench-private-eval/
  hidden tests
  evaluator service
  expected scoring fixtures
```

For MVP, keep one repo until the runner works. Then split hidden evaluator assets into a private repo or separate machine.

---

## 27. Implementation Stack

Use Python.

Recommended stack:

- Python 3.12+
- uv
- Typer for CLI
- Pydantic for schemas
- Rich for terminal output
- SQLite for local index
- Jinja2 for HTML reports
- Docker CLI subprocess first
- Docker SDK later only if needed

Reason:

The product is orchestration-heavy. Python is the fastest and most flexible option for YAML schemas, subprocesses, Docker orchestration, SQLite indexing, report generation, and file artifact management.

---

## 28. Build Order

Implement in this exact order.

### Milestone 1: Project Skeleton

Deliverables:

- uv project
- `pibench` CLI
- package layout
- basic config loading
- initial README

Commands:

```bash
pibench --help
pibench doctor
```

### Milestone 2: Schemas

Deliverables:

- task schema
- setup schema
- validation commands
- helpful validation errors

Commands:

```bash
pibench task validate <task>
pibench setup validate <setup>
```

### Milestone 3: Run Directory Creation

Deliverables:

- run ID generation
- run directory layout
- metadata writing
- resolved task/setup writing

### Milestone 4: Docker Agent Image

Deliverables:

- `pibench-agent` Dockerfile
- Docker build command
- dummy command execution in container
- stdout/stderr capture
- timeout support

Important: start with dummy runs before integrating Pi.

### Milestone 5: Git Worktree Cache

Deliverables:

- cached bare repo clone
- fresh worktree per run
- clean checkout by commit
- git status capture

### Milestone 6: Dummy Agent Runner

Deliverables:

- task setup commands
- dummy agent command
- patch capture
- changed files capture
- diff stat capture

Purpose:

Prove the benchmark mechanics work before adding Pi complexity.

### Milestone 7: Pi Adapter

Deliverables:

- copy Pi config into run
- copy local skills into run
- create fresh session dir
- pass explicit env keys
- run Pi inside container
- capture stdout/stderr/events
- enforce timeout/no-output

### Milestone 8: Visible Evaluation

Deliverables:

- run visible eval commands
- capture logs
- parse basic test result if possible
- mark visible pass/fail

### Milestone 9: Local Hidden Evaluator

Deliverables:

- evaluator interface
- local evaluator container
- apply patch to clean repo
- mount hidden tests only into evaluator
- run hidden eval
- return score JSON

### Milestone 10: Scoring

Deliverables:

- correctness score
- test behavior score
- patch hygiene score
- efficiency score
- total score
- failure taxonomy mapping
- diagnostics flags

### Milestone 11: Redaction and Security Checks

Deliverables:

- env value redaction
- token pattern redaction
- patch secret scanner
- unsafe env allowlist rejection
- redacted log artifacts

### Milestone 12: SQLite Index

Deliverables:

- write run metadata to SQLite
- query results
- aggregate by setup/task

### Milestone 13: Reports

Deliverables:

- terminal table
- static HTML report
- artifact links
- failure breakdown
- setup ranking

### Milestone 14: SSH Evaluator

Deliverables:

- copy patch to evaluator machine
- run remote evaluator command
- fetch score/logs
- validate evaluator commit/hash

---

## 29. Acceptance Criteria

V1 is complete when all of the following are true:

1. At least 10 private tasks exist.
2. At least 3 Pi setups exist.
3. Pi runs inside Docker.
4. Each run uses a fresh Pi session.
5. Each run starts from a fresh git worktree.
6. Skills and Pi config are copied into the run.
7. The agent receives only explicit LLM API keys.
8. No GitHub credentials or SSH credentials are passed to the agent.
9. Hidden tests are evaluated outside the agent environment.
10. Every run produces patch, logs, metadata, score, and redacted transcript.
11. Reports compare setups by score, pass rate, cost, time, and failure type.
12. Secret redaction works on logs and patches.
13. The system can run one task against one setup.
14. The system can run one task pack against multiple setups.
15. The system can run adaptive repeat modes.
16. Setup failures are distinguished from agent failures.
17. Hidden test failures are distinguished from visible test failures.
18. Reports include confidence level.
19. The system can answer: “Which Pi setup is currently best for my coding work?”

---

## 30. Risks and Mitigations

### 30.1 Hosted Model Drift

Risk:

Hosted models may change over time.

Mitigation:

- record model IDs
- record provider
- record dates
- record raw usage
- repeat important comparisons
- avoid claiming perfect determinism

### 30.2 Hidden Test Leakage

Risk:

Agent may access hidden tests or evaluator repo.

Mitigation:

- keep hidden repo private
- do not pass GitHub credentials
- do not pass SSH keys
- do not mount host home
- use separate evaluator machine/service
- scan logs for suspicious access attempts

### 30.3 Benchmark Overfitting

Risk:

Setups become optimized for the small task set.

Mitigation:

- maintain private tasks
- version tasks
- add new tasks over time
- use hidden tests
- avoid public leaderboard behavior in V1

### 30.4 Cost Explosion

Risk:

Repeated benchmark runs may become expensive.

Mitigation:

- smoke/comparison/publication repeat modes
- max cost budgets
- max timeout
- no-output timeout
- cost reporting
- smaller task packs for development

### 30.5 Flaky Tests

Risk:

Task tests may be flaky and produce misleading results.

Mitigation:

- validate tasks before benchmark use
- run task eval without agent as baseline
- identify flaky tasks
- mark task health
- keep task versions

### 30.6 Setup Failures Misclassified as Agent Failures

Risk:

Failed installs or Docker issues may be blamed on Pi.

Mitigation:

- classify `setup_failure`
- track whether agent started
- separate setup time from agent time
- separate evaluator failure from agent failure

### 30.7 Redaction Failure

Risk:

Secrets may leak into logs or patches.

Mitigation:

- explicit env allowlist
- redaction of known values
- pattern-based redaction
- patch scanning
- no broad credentials in container
- raw logs stored privately

---

## 31. Open Questions

These do not block V1, but should be resolved during implementation:

1. Exact Pi CLI package/install command.
2. Exact Pi non-interactive invocation mode.
3. Whether Pi exposes structured JSON/event stream usage data.
4. Best way to parse token/cost metrics from Pi output.
5. Whether cost can be enforced live or only after completion.
6. Whether evaluator should be SSH before or after static reports.
7. Whether hidden tests should live in a separate private repo immediately or after local evaluator MVP.
8. Exact first 10 task repositories/fixtures.
9. Exact 3 initial Pi setups.
10. Whether to use Docker CLI only or add Docker SDK after MVP.

---

## 32. Recommended Initial Setups

Create at least three setups for V1.

### 32.1 Baseline Setup

```text
pi-baseline-sonnet
```

Characteristics:

- conservative Pi config
- minimal custom skills
- standard `AGENTS.md`
- standard `SYSTEM.md`
- strong model

### 32.2 Skill-Enhanced Setup

```text
pi-grill-or-browser-skill-sonnet
```

Characteristics:

- same model as baseline
- same prompt/config except selected skill changes
- used to test whether skills help or hurt

### 32.3 Cheaper/Faster Setup

```text
pi-baseline-fast-model
```

Characteristics:

- same Pi config as baseline
- cheaper/faster model
- useful for cost-performance tradeoff

The first comparison should change one dimension at a time when possible.

---

## 33. Recommended First Implementation Task

Do not start with Pi.

Start with a dummy benchmark task and dummy agent.

First end-to-end test:

1. Define a tiny TypeScript repo task.
2. Run a dummy shell command in Docker that edits one file.
3. Capture patch.
4. Run visible tests.
5. Run local evaluator.
6. Produce score.
7. Generate terminal report.

Only after that should Pi be integrated.

Reason:

Benchmark infrastructure bugs are easier to debug without Pi/model/API complexity.

---

## 34. Final Product Statement

`pi-bench-lab` is a reproducible, local-first benchmark lab for testing complete Pi Coding Agent setups against realistic private tasks. It runs Pi in Docker, isolates hidden tests from the agent, captures patches and transcripts, scores correctness and quality, and produces reports that help decide which model, skills, prompts, and Pi configuration are best for real coding work.

The V1 product succeeds when it replaces subjective setup experimentation with repeatable evidence.
