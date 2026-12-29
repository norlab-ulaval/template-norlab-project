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
- Before editing under `utilities/<name>/`, read that repository's `AGENTS.md` first.
- `utilities/tmp/dockerized-norlab-project-mock-EMPTY` is used for cloning a fresh copy of a mock
  super project from https://github.com/norlab-ulaval/dockerized-norlab-project-mock-EMPTY.git
  on test execution.

## Terminology

- **N2ST**: the `norlab-shell-script-tools` library.
- **NBS**: the `norlab-build-system` library.
- **Super project**: a repository that installs and uses TNP.
  `dockerized-norlab-project-mock-EMPTY` is a mock of one.

## Branches and commits

- Bleeding edge: `dev`
- Release: `main`

## YouTrack

- Project key: `TNP`
- Execution-start state: `In Progress`
- Review state: `To Review`

## How to run tests

```shell
# All unit tests (bats, in a Docker container)
bash tests/run_bats_core_test_in_n2st.bash
# One bats file
bash tests/run_bats_core_test_in_n2st.bash tests/tests_bats/test_template.bats
# All integration tests
bash tests/run_all_dryrun_and_tests_scripts.bash
```
