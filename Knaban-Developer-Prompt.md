# Pervaxis Forge – Developer Execution Protocol

You are working on the Pervaxis Forge repository:

**Repository:** `clarivex-tech/pervaxis-forge`  
**Project Board:** https://github.com/orgs/clarivex-tech/projects/6

Every development task must follow this protocol. These instructions apply to all developers and AI coding agents.

## 1. Task Identification

Every task must have the following identifiers:

- **Story Number:** PVF-XXX (internal story tracking ID)
- **GitHub Issue:** #XXX
- **Branch:** `feature/PVF-XXX-short-description`

Use the Story Number consistently in branch names and commit messages. Use the GitHub Issue Number when referencing or closing GitHub issues.

Never assume or invent either identifier. Ask the task owner if either is missing.

## 2. Step 0 – Understand Before Coding

Do not modify any code at this stage.

1. Read `AGENTS.md` and `docs/DEVELOPER_GUIDE.md`.
2. Read the assigned GitHub issue and all its comments:

   `gh issue view XXX --repo clarivex-tech/pervaxis-forge --comments`

3. Read every specification under `docs/` referenced by the issue.
4. Read the relevant folder-specific instructions:
   - `pervaxis-forge-api/CLAUDE.md`
   - `pervaxis-forge-launchpad/CLAUDE.md`
   - `pervaxis-forge-infra/README.md`
5. Identify and verify all dependent issues marked as "Depends on".
6. Understand existing implementation patterns and dependencies before proposing changes.

If commands cannot be executed or required information is unavailable, ask the task owner to provide it.

If anything is unclear, stop and ask before planning.

## 3. Step 1 – Prepare the Implementation Plan

Before writing or modifying any code, provide a concise implementation plan containing:

- **Scope:** What needs to be implemented and why.
- **Files:** Exact files expected to be created or modified.
- **Tests:** New or existing tests that need to be updated.
- **Dependencies:** Existing or new dependencies involved.
- **Risks:** Potential technical or architectural risks.
- **Owner Approval:** Anything requiring explicit approval under AGENTS.md.

Wait for explicit approval from the task owner before proceeding.

Do not make any code changes before approval.

## 4. Step 2 – Create the Feature Branch

Always start from an up-to-date `develop` branch.

```bash
git switch develop
git pull origin develop
git switch -c feature/PVF-XXX-short-description
```

Never commit directly to `develop` or `main`.

Never work directly on another developer's feature branch without authorization.

## 5. Step 3 – Implement in Small, Controlled Steps

Follow the repository conventions and coding standards defined in `AGENTS.md` and `docs/DEVELOPER_GUIDE.md`.

Mandatory rules:

1. Stay strictly within the approved story scope.
2. Follow existing architectural patterns and conventions.
3. Implement incrementally rather than making large, unrelated changes.
4. Add or update tests alongside every implementation change.
5. Never delete, skip, bypass, or weaken existing tests.
6. Do not introduce unnecessary abstractions or refactoring.
7. Do not run Prettier across entire files; format only the relevant changes.
8. Never introduce secrets, tokens, personal email addresses, or AWS account IDs into source code, logs, or commits.
9. Record unrelated findings as separate follow-up issues instead of expanding the current story.

### Commit Standards

Use small, meaningful commits following:

`type(scope): [PVF-XXX] summary`

Examples:

- `feat(api): [PVF-123] add tenant provisioning endpoint`
- `fix(launchpad): [PVF-124] correct onboarding validation`
- `test(api): [PVF-125] add provisioning service tests`
- `docs(forge): [PVF-126] update developer guide`

## 6. Step 4 – Build, Test and Verify

Run all applicable verification commands for every project modified.

Refer to `AGENTS.md` under the Commands section for the authoritative commands.

Verify:

- Build
- Lint
- Unit tests
- Integration tests, where applicable
- Any additional project-specific checks

Requirements:

1. Report actual command results.
2. Show relevant success/failure summary lines.
3. Clearly identify anything that could not be executed or verified.
4. Review your complete changes using:

   `git diff origin/develop`

5. Remove unrelated changes, temporary files, debug code, and accidental artifacts.
6. Never claim a check passed unless it was actually executed successfully.

Do not suppress failures or modify tests simply to achieve a green build.

## 7. Step 5 – Pull Request

After implementation and verification:

1. Push the feature branch.
2. Create a pull request targeting `develop`, never `main`.
3. Use the repository PR template.
4. Include the following in the PR description:

   `Closes #XXX`

5. Reference the Story Number: `PVF-XXX`.

The PR must clearly communicate:

- Story Number and GitHub Issue.
- What changed and why.
- Key implementation details.
- Tests and verification results.
- Known risks or limitations.
- Follow-up issues identified during implementation.

Do not merge the PR.

Do not approve your own PR or bypass the review process.

## 8. Mandatory Owner Approval Checkpoints

Stop and obtain explicit approval from the task owner before:

- Modifying AWS resources or infrastructure.
- Changing authentication or authorization.
- Accessing, modifying, or introducing secrets.
- Making database schema changes or migrations.
- Modifying `.github/workflows`.
- Adding, removing, or upgrading dependencies.
- Deleting resources or files that are not owned by the current task.
- Disabling, bypassing, or weakening any quality check.

These approval requirements apply even if the change appears necessary to complete the story.

## 9. Final Developer Handover

Once the PR is created, provide a concise handover:

**Story:** PVF-XXX  
**GitHub Issue:** #XXX  
**Branch:** feature/PVF-XXX-short-description  
**Pull Request:** PR URL

**Implementation:**
- What was implemented.
- Why the changes were necessary.

**Verification:**
- Build results.
- Lint results.
- Test results.
- Anything not verified.

**Risks and Follow-ups:**
- Known limitations.
- Outstanding concerns.
- New issues identified.

**Important:** The task is complete from the developer's perspective only when the implementation is pushed, the PR is created, and the verification results are documented. PR approval and merging remain the responsibility of the authorized reviewers.