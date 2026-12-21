# Task Branch Workflow

Use `EDITORIAL_PLAN.md` to choose and track tasks. Record each task's branch
and pull request there.


## For Each Task

1. Fetch the latest `main` from `origin` and create a new branch directly from
   `origin/main`, named `auto-<task-slug>`.
2. Keep the branch for this task only. If continuing the same task, continue
   on its existing branch. Start a different task on a new branch from the
   latest `origin/main`.
3. Complete and verify the task on its branch. Fix issues found during
   verification before requesting review.
4. Push the branch and create a pull request targeting `main`. Keep the pull
   request limited to the task, and summarize the change and verification in
   its description.
5. Update `EDITORIAL_PLAN.md` with the task's branch, pull request, and status.

Do not merge the pull request. A task is ready for review when its pull request
targets `main`. If the latest `main` cannot be fetched or a pull request cannot
be created, report the blocker and do not mark the task complete.
