@AGENTS.md

## Bug fix workflow

Follow these steps, in order, whenever you fix a bug in this repository. End every step with a
report that carries evidence: the commands run, their results, and the relevant log excerpts.
Stop and wait for the user's approval after step 0 and after step 2.

0. **Analyze and scope.** Find the root cause (file and line). State the bug's scope: which
   conditions trigger it and which do not. Search the repository for the same pattern elsewhere.
   List the test cases in three groups: A (reproduce the bug, must fail on `master`), B
   (regression, must pass both before and after the fix), and out of scope (with the reason).
   **Wait for the user to approve the list.**
1. **Reproduce.** Create a branch from `master` with a short, descriptive name (e.g.
   `fix/restore-cross-fs`). Write the group A tests and run them on the unmodified code. Check
   that each one fails for the right reason: the error matches the root cause, not a compile
   error, a setup failure or a failed precondition. Report each test with its exception and
   message.
2. **Plan the fix.** Describe the change, the files and functions it touches, and the options
   considered. Assess the impact: public API (MiMa), performance, user-facing behavior (a
   user-facing change or more than about 100 changed lines needs an agreed GitHub issue, see
   `CONTRIBUTING.md`), and whether it touches `PROTOCOL.md` or `protocol_rfcs/` (then follow
   `protocol_rfcs/AGENTS.md`). **Wait for the user to approve the plan.**
3. **Regression tests.** Write the group B tests and run them on `master`, before the fix: they
   must all pass, which shows they describe the existing correct behavior.
4. **Implement the fix.** Make the smallest change that fixes the approved scope. Run group A
   (now passing), group B (still passing) and the existing related suites. Report each test's
   result before and after the fix.
5. **Integration tests**, only once step 4 is fully green: with real or realistic components,
   such as Spark, Unity Catalog (catalog-managed tables), or real storage (e.g. S3A on MinIO).
   If the environment cannot run one (no Docker, network or credentials), say what is blocked
   instead of skipping it silently.
6. **End-to-end tests, if needed:** a real user scenario from start to finish. If you decide
   none is needed, say why.
7. **Quality checks:** scalastyle and formatting, compilation against the supported Spark
   versions when relevant, and a self-review of the diff (no dead code, unused imports or wrong
   comments).
8. **Commit, push, PR.** Sign off every commit (`git commit -s`), start titles with a component
   tag, keep one concern per PR. Prefer two commits (the reproducing tests, then the fix with
   the remaining tests) and put both in the same PR. Push or open a PR only when the user agrees,
   following the repository's PR template.

Never skip, disable or loosen a test to get a green result.
