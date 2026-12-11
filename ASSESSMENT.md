# Candidate Tasks

The repository contains a static website and a GitHub Actions workflow. The pipeline is broken. Diagnose and repair it.

## Task 1 — Inspect the pipeline

1. Open the Actions tab and inspect the failed run.
2. Identify the workflow trigger, jobs, runner, steps and dependencies.
3. Read the complete error message for each failed step.
4. Record the first failing step and the likely root cause before editing.


## Task 2 — Debug GitHub Actions 

Fix the workflow so that it:

1. Runs on pushes to the intended default branch and on pull requests.
2. Checks out the repository.
3. Validates the static site files.
4. Packages the site into an output directory.
5. Uploads the package as a workflow artifact.

Do not remove the validation or packaging steps. Used ai comment in ci.yml. Do not replace meaningful checks with `echo "success"`.

## Task 3 — Linux and shell troubleshooting 

Use the Codespaces terminal to inspect and run the supplied scripts.

Demonstrate that you can use commands such as:

- `pwd`, `ls -la`, `find`
- `cat`, `less`, `grep`
- `bash -x scripts/validate-site.sh`
- `echo`, `env`, `printenv`
- `chmod`, `stat`
- `git status`, `git diff`, `git log`

Explain the difference between a command returning exit code `0` and a non-zero exit code, and why that matters to GitHub Actions.

## Task 4 — Verify and submit

1. Commit your changes.
2. Push your branch.
3. Confirm the workflow runs successfully.
4. Download or inspect the generated artifact.
5. Share the commit hash and explain the fixes.

## Discussion questions

Be ready to explain:

- What is the difference between `push` and `pull_request` triggers?
- What does `actions/checkout` do?
- What is the purpose of `GITHUB_WORKSPACE`?
- How do job-level and step-level `if` conditions work?
- How do you pass values between steps using `$GITHUB_OUTPUT`?
- How do you store sensitive values using GitHub Secrets?
- What is the difference between a workflow artifact and a cache?
- How would you debug a workflow that works locally but fails on `ubuntu-latest`?
