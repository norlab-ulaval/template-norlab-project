# template-norlab-project (TNP)

## Description

TNP is a template repository for code-related research projects. It is meant to help kick-start
repository creation by enabling software engineering research-oriented best practice.

## Layout

- `src/` contains repository source code.
- `tests/` contains tests files.
- `tests/tests_bats/` contains N2ST bats framework files that are mainly used for unit-testing.
- `tests/tests_dryrun_and_tests_scripts/` contains integration tests.
- `artifact/` contains project artifact such as experimental log, plot and rosbag.
- `utilities/` contains external libraries such as N2ST, NBS and a mock repository.
- `utilities/tmp/dockerized-norlab-project-mock-EMPTY` is used for cloning a fresh copy of a mock
  super project from https://github.com/norlab-ulaval/dockerized-norlab-project-mock-EMPTY.git
  on test execution.
- `.junie/plans/` contains the plans and `.junie/ai_artifact/reports/` the reports. Older
  references to `.junie/active_plans/`, `.junie/ai_artifact/plans/` or
  `.junie/ai_ignored/archive_plans/` now mean `.junie/plans/`; the file names did not change.

## Terminology

- **N2ST**: the `norlab-shell-script-tools` library.
- **NBS**: the `norlab-build-system` library.
- **Super project**: a repository that installs and uses TNP.
  `dockerized-norlab-project-mock-EMPTY` is a mock of one.

## Branches and commits

- Bleeding edge: `dev`
- Release: `main`
- Create a branch only when the user asks for one. Branch from the bleeding-edge branch.
- Name a branch `<type>-<short-description>-<ISSUE-ID>`, where `<type>` is a Conventional Commits
  type, e.g. `feat-add-agents-file-TNP-80`.
- Never commit to a release, pre-release or bleeding-edge branch; send changes there through a
  pull request.
- Commit only when the user asks. Use a Conventional Commits message with `[ISSUE-ID]` in the
  subject.
- `CHANGELOG.md` is generated from commit messages by `semantic-release`; do not edit it. For a
  breaking change, use `!` in the commit subject and include a `BREAKING CHANGE:` footer with the
  migration note.

## YouTrack

- Project key: `TNP`
- Execution-start state: `In Progress`
- Review state: `To Review`

Use these state names exactly and verify that they are permitted by the YouTrack field schema.

## How to run tests

```shell
# All unit tests (bats, in a Docker container)
bash tests/run_bats_core_test_in_n2st.bash
# One bats file
bash tests/run_bats_core_test_in_n2st.bash tests/tests_bats/test_template.bats
# All integration tests
bash tests/run_all_dryrun_and_tests_scripts.bash
```
