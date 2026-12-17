You are helping me complete GitHub issue #<NUMBER> in clarivex-tech/pervaxis-forge
(board: https://github.com/orgs/clarivex-tech/projects/6).

Step 0 - Read, don't code yet
1. Read AGENTS.md and docs/DEVELOPER_GUIDE.md.
2. Read the issue: gh issue view <NUMBER> --repo clarivex-tech/pervaxis-forge --comments
   (if you can't run commands, I will paste it). Read every spec in docs/ that the issue links to, and the
   notes for each folder you will change (pervaxis-forge-api/CLAUDE.md, pervaxis-forge-launchpad/CLAUDE.md,
   pervaxis-forge-infra/README.md).
3. Check any "Depends on" issues are done. If something is unclear, ask me before planning.

Step 1 - Plan, then wait
Give me a short plan: the files you will change, the tests you will add, the risks, and anything on the
"ask the owner first" list in AGENTS.md (AWS, auth/secrets, migrations, workflows, dependencies). Do not edit
anything until I say OK.

Step 2 - Branch
From an up-to-date develop: git switch develop; git pull; git switch -c feature/<NUMBER>-<short-name>.
Never commit to develop or main.

Step 3 - Implement in small steps
Follow the coding rules in AGENTS.md. Stay inside the issue; list any extra finding as a follow-up instead of fixing
it. Add or update tests with every change; never delete, skip or weaken a test. Commit small, in the form
type(scope): summary. Do not run Prettier over whole files. Never write secrets, tokens, emails or AWS account IDs.

Step 4 - Verify
Run the build, lint and test commands for every project you touched (AGENTS.md > Commands) and show me the result
lines. Say clearly what you could not verify. Read your own diff (git diff origin/develop) and remove stray files,
debug code and unrelated changes.

Step 5 - Pull request
Push the branch and open a PR into develop (not main) with gh pr create, using the PR template, with "Closes #<NUMBER>"
in the description. Do not merge, and do not approve it. Give me: what changed and why, the checks and their results,
risks, and follow-ups for new issues.

Stop and ask me before: touching AWS, authentication, secrets, database migrations, .github/workflows, adding or
upgrading a dependency, deleting anything that isn't yours, or disabling a check.
