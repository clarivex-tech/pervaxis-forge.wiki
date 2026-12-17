# Pervaxis Forge – Developer Execution Protocol

You are working on the Pervaxis Forge repository.

**Repository:** `clarivex-tech/pervaxis-forge`  
**Project Board:** https://github.com/orgs/clarivex-tech/projects/6

This protocol is mandatory for all developers and AI coding agents working on Pervaxis Forge.

The objective is to ensure every implementation is aligned with business requirements, existing architecture, repository standards, and engineering quality expectations.

---

## 1. Task Identification

Every development task must have the following identifiers:

- **Story Number:** PVF-XXX (internal story tracking ID)
- **GitHub Issue:** #XXX

The task owner will provide these identifiers.

Never assume, invent, or independently assign either identifier. If either is missing, ask the task owner.

Use the Story Number consistently throughout the development lifecycle.

Naming conventions:

- **Branch:** `feature/PVF-XXX-short-description`
- **Commit:** `type(scope): [PVF-XXX] summary`
- **PR:** Include Story Number and GitHub Issue Number.
- **PR closure:** Include `Closes #XXX`.

---

## 2. Step 0 – Understand Before Coding

Do not modify any code at this stage.

### 2.1 Understand Repository Instructions

Read:

1. `AGENTS.md`
2. `docs/DEVELOPER_GUIDE.md`

Read the relevant folder-specific instructions:

- `pervaxis-forge-api/CLAUDE.md`
- `pervaxis-forge-launchpad/CLAUDE.md`
- `pervaxis-forge-infra/README.md`

Only the instructions relevant to the affected areas need to be applied, but do not skip repository-wide instructions.

### 2.2 Understand the GitHub Story

Read the assigned GitHub issue and all comments:

`gh issue view XXX --repo clarivex-tech/pervaxis-forge --comments`

Then:

1. Read every specification under `docs/` referenced by the issue.
2. Understand the problem statement and business context.
3. Identify expected functionality and acceptance criteria.
4. Check all dependencies marked as "Depends on".
5. Verify that dependent issues are completed.
6. Review related existing implementations where necessary.

If commands cannot be executed or required information is unavailable, ask the task owner to provide it.

### 2.3 Story Understanding and Architecture Alignment

Before preparing the implementation plan, demonstrate your understanding of the story.

Explain:

**Business Understanding**
- What business problem does this story solve?
- Why is this functionality needed?
- What is the expected outcome?

**Functional Understanding**
- What functionality needs to be implemented?
- What are the expected inputs, outputs, and behaviors?
- What acceptance criteria must be satisfied?
- What are the relevant edge cases and failure scenarios?

**Architecture Understanding**
- Which existing Pervaxis capabilities, modules, services, or components are relevant?
- How does this story fit into the existing Pervaxis architecture?
- Which existing implementations or patterns should be reused?
- Are there any architectural gaps or missing capabilities?

**Implementation Boundaries**
- What is explicitly included in the story?
- What is outside the story's scope?
- Are there any assumptions that require clarification?

Do not invent requirements or make assumptions when the issue is ambiguous. Ask the task owner for clarification.

---

## 3. Step 1 – Prepare the Implementation Plan

Based on the story understanding and architecture analysis, provide a concise implementation plan.

Include:

1. **Business Understanding:** Your interpretation of the problem and expected outcome.
2. **Technical Approach:** How the implementation will satisfy the business requirements.
3. **Architecture Alignment:** Existing Pervaxis capabilities and patterns to reuse.
4. **Files:** Exact files expected to be created or modified.
5. **Tests:** New or existing tests that need to be added or updated.
6. **Dependencies:** Existing and potentially new dependencies.
7. **Risks:** Technical, architectural, security, and operational risks.
8. **Owner Approval:** Anything requiring explicit approval under `AGENTS.md`.

Identify any gaps between the business requirement and existing Pervaxis capabilities.

Do not expand the story scope to address unrelated architectural gaps. Document them as follow-up items.

**Approval Gate:**

Present the plan to the task owner and wait for explicit approval.

Do not modify code, configuration, infrastructure, or other project files until approval is received.

---

## 4. Step 2 – Create the Feature Branch

Always start from an up-to-date `develop` branch.

```bash
git switch develop
git pull origin develop
git switch -c feature/PVF-XXX-short-description
```

Rules:

- Never commit directly to `develop` or `main`.
- Never work directly on another developer's feature branch without authorization.
- Ensure the branch name contains the Story Number.

---

## 5. Step 3 – Implement in Small, Controlled Steps

Follow all coding standards and architectural conventions defined in:

- `AGENTS.md`
- `docs/DEVELOPER_GUIDE.md`
- Relevant folder-specific instructions.

Mandatory rules:

1. Stay strictly within the approved story scope.
2. Follow existing architectural patterns and conventions.
3. Reuse existing Pervaxis capabilities before introducing new implementations.
4. Avoid unnecessary abstractions, duplication, and refactoring.
5. Implement incrementally rather than making large, unrelated changes.
6. Add or update tests alongside every implementation change.
7. Never delete, skip, bypass, or weaken existing tests.
8. Do not run Prettier across entire files; format only relevant changes.
9. Never introduce secrets, tokens, personal email addresses, or AWS account IDs into source code, logs, or commits.
10. Record unrelated findings as separate follow-up issues instead of expanding the current story.

### Commit Standards

Use small, meaningful commits following:

`type(scope): [PVF-XXX] summary`

Examples:

- `feat(api): [PVF-123] add tenant provisioning endpoint`
- `fix(launchpad): [PVF-124] correct onboarding validation`
- `test(api): [PVF-125] add provisioning service tests`
- `docs(forge): [PVF-126] update developer guide`

---

## 6. Step 4 – Build, Test and Verify

Run all applicable verification commands for every project modified.

Refer to `AGENTS.md` under the Commands section for authoritative commands.

Verify:

- Build
- Lint
- Unit tests
- Integration tests, where applicable
- Additional project-specific checks

Requirements:

1. Report actual command results.
2. Show relevant success/failure summary lines.
3. Clearly identify anything that could not be executed or verified.
4. Review all changes using:

   `git diff origin/develop`

5. Remove unrelated changes, temporary files, debug code, and accidental artifacts.
6. Never claim a check passed unless it was actually executed successfully.
7. Never suppress failures or modify tests simply to achieve a green build.

Verify that the implementation satisfies the story's acceptance criteria.

---

## 7. Step 5 – Pull Request

After implementation and verification:

1. Push the feature branch.
2. Create a pull request targeting `develop`, never `main`.
3. Use the repository PR template.
4. Include `Closes #XXX` in the PR description.
5. Reference the Story Number: `PVF-XXX`.

The PR must clearly communicate:

- Story Number and GitHub Issue.
- Business problem addressed.
- What changed and why.
- Key implementation details.
- Acceptance criteria satisfied.
- Tests and verification results.
- Known risks or limitations.
- Follow-up issues identified during implementation.

Do not merge the PR.

Do not approve your own PR or bypass the review process.

---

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

---

## 9. Final Developer Handover

Once the PR is created, provide a concise handover.

**Story:** PVF-XXX  
**GitHub Issue:** #XXX  
**Branch:** feature/PVF-XXX-short-description  
**Pull Request:** PR URL

**Business Outcome**
- What business problem was addressed?
- What functionality was delivered?

**Implementation**
- What was implemented?
- Which Pervaxis capabilities were reused?
- Which architectural components were affected?

**Acceptance Criteria**
- List the acceptance criteria and their implementation status.

**Verification**
- Build results.
- Lint results.
- Unit and integration test results.
- Anything not verified.

**Risks and Follow-ups**
- Known limitations.
- Outstanding concerns.
- New issues identified.

The task is complete from the developer's perspective only when the implementation is pushed, the PR is created, and verification results are documented.

PR approval and merging remain the responsibility of authorized reviewers.

---

## 10. Non-Negotiable Engineering Principles

Every developer and AI coding agent must follow these principles:

1. Understand the business requirement before writing code.
2. Understand the existing architecture before designing a solution.
3. Reuse existing Pervaxis capabilities wherever possible.
4. Never introduce functionality outside the approved story scope.
5. Never compromise security, quality, or existing tests.
6. Ask before making changes that require owner approval.
7. Provide evidence for implementation and verification claims.
8. Maintain traceability from Story Number to branch, commits, issue, and PR.

**Remember: The objective is not merely to complete a GitHub issue. It is to deliver the right business functionality while preserving the integrity and architectural consistency of Pervaxis Forge.**