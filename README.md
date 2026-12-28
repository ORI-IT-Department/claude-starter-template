# claude-starter-template

A starting point for projects built with Claude Code. It sets up an
orchestrator session that delegates to coding agents, has separate agents test
and review the work before each commit, and lets Claude run for long stretches
on safe tasks without stopping to ask.

## What is in here

| File | Purpose |
|---|---|
| `CLAUDE.md` | Instructions every session reads: commands, the orchestration loop, and what needs a person's approval |
| `scripts/project.conf` | The one file to edit per project: your setup, lint, test, and build commands |
| `scripts/check.sh` | Single entry point that runs those commands; used by agents, hooks, and CI |
| `.claude/agents/implementer.md` | Agent that writes code for one unit of work |
| `.claude/agents/test-runner.md` | Agent that runs the checks and reports results; cannot edit files |
| `.claude/agents/reviewer.md` | Agent that reviews the diff independently; cannot edit files |
| `.claude/workflows/build-feature.js` | Saved workflow: plan, implement, verify, and fix, as a script |
| `.claude/settings.json` | Permission rules (fewer prompts for safe commands) and hook registration |
| `.claude/hooks/session-start.sh` | Installs dependencies when a cloud session starts |
| `.claude/hooks/pre-commit-gate.sh` | Blocks `git commit` when the checks fail |
| `.github/workflows/ci.yml` | Runs the same checks on every pull request |
| `.github/pull_request_template.md` | Layout for pull request descriptions |

## Starting a new project

1. On GitHub, mark this repository as a template (Settings, then General, then
   "Template repository"), and choose **Use this template** to create the new
   repository.
2. Make sure the Claude GitHub App has access to the new repository:
   https://claude.ai/connect-github
3. Edit `scripts/project.conf` with your real commands. The template ships
   with an example test (`tests/check_test.sh`, which checks `scripts/check.sh`
   itself) wired to `TEST_CMD`; replace it with your real test command. Lint,
   build, and setup are still empty.
4. Add your toolchain step to `.github/workflows/ci.yml`, and turn on
   `CHECK_STRICT` there.
5. Fill in the two `TEMPLATE` sections in `CLAUDE.md`.
6. In GitHub, protect the default branch: require a pull request and require
   the `checks` status to pass before merging. Do this in every new
   repository. Do not assume the template's own branch protection carries
   over; check under Settings, then Branches.

## Using it in a session

Start a Claude Code session on the repository and describe the task. Claude
follows the loop in `CLAUDE.md`: plan, delegate to `implementer`, verify with
`test-runner` and `reviewer`, then commit and open a draft pull request.

For larger tasks, ask for the workflow by name:

> Use the build-feature workflow to add CSV export to the reports page.

Workflows only run when you ask for one, because they use more tokens than a
single session.

To let Claude run longer without prompts in a cloud session, choose **Auto**
in the permission mode dropdown next to the prompt box. That option appears
only if your organization allows it.

## Invariants

An invariant is one plain-language sentence saying what must always, or never,
be true of the changed behavior. For example:

- A non-admin can never change another person's profile.
- Importing the same file twice never creates duplicate records.
- A failed save always leaves the previous data unchanged.

The orchestrator (or the workflow's planner) writes them, so the agent writing
the code does not set the rules it is judged by. The implementer writes a test
for each one, and the reviewer checks each one independently. You can also
state your own when you describe a task.

This is testing, not proof, and it is only as good as the invariants written. A
rule that nobody wrote down may not be checked.

## Safety model

Long unattended runs are safe because of layers that do not depend on Claude
behaving well:

- **Branch protection and CI** on GitHub decide what reaches the default branch.
- **The commit gate hook** is run by the Claude Code harness, not by the model.
- **Deny rules** in `.claude/settings.json` block force pushes, hard resets,
  and reads of `.env` files.
- **Read-only agents**: the test-runner and the reviewer have no edit tools.

## Known limits

- A step left empty in `scripts/project.conf` is skipped with a warning. Until
  you fill it in, that check verifies nothing.
- `.claude/settings.json` is read by cloud sessions only when one repository is
  attached to the session.
- The commit gate runs the full check suite on each commit. If your suite is
  slow, point `TEST_CMD` at a fast subset and leave the full suite to CI.
