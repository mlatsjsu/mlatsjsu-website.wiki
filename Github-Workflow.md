# Github Youtube Tutorial

Checkout this video to see how to create issues, commit/push changes, and make pull requests in this repository.

[![Github Tutorial](https://img.youtube.com/vi/9H3ct20Td4k/0.jpg)](https://www.youtube.com/watch?v=9H3ct20Td4k)

# Workflows

## Branch Naming

The branch naming convention is as follows:
* For new features: `<issue-num>-feature-<description>`
* For bug fixes: `<issue-num>-bug-<description>`
* For hotfixes: `<issue-num>-hotfix-<description>`
* For documentation: `<issue-num>-docs-<description>`
* For refactoring: `<issue-num>-refactor-<description>`
* For improvements: `<issue-num>-improve-<description>`

## Commit Guidlines

* Commit and push frequently.
* Commit messages should be meaningful and descriptive.
* Ensure commits are relavant to the branch topic.

## Creating Issues

* Title format: `[Label] Title`
    * Labels: `Feature`, `Bug`, `Hotfix`, `Documentation`, `Refactor`, `Improve`
* Workflow:
    1. Claim the issue by assigning it to yourself.
    2. Add the appropriate labels to the issue.
    3. Add the issue to the [ML@SJSU Website](https://github.com/orgs/mlatsjsu/projects/2) project.
    4. Provide visuals or a detailed description of the feature/improvement.
    5. Link a branch to the issue.
    6. Update issue status on the [ML@SJSU Website](https://github.com/orgs/mlatsjsu/projects/2) kanban board.

## Pull Requests (PRs):

* Title format: `[Label] Title`
    * Labels: `Feature`, `Bug`, `Hotfix`, `Documentation`, `Refactor`, `Improve`
* Keep PRs small and focused. Ideally under 500 lines of code.
* Workflow:
    1. Assign the PR to the appropriate reviewer.
    2. Add the appropriate labels to the PR.
    3. Add the pull request to the [ML@SJSU Website](https://github.com/orgs/mlatsjsu/projects/2) project.
    3. Provide a detailed description of the changes made.
    4. In the PR description, link to the related issue using keywords like `Resolves #<issue-num>` or `WIP #<issue-num>`.
    5. Ensure the PR passes all checks before merging.