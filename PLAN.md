# GitHub Mastery Plan for Managing a Dev Team

6 weeks, about 1 hour a day, half of it hands-on in a practice repo.

Core idea: Git is the tool on your machine; GitHub is the platform the team collaborates on.
Team management is roughly 30% Git commands and 70% clear rules plus correct GitHub settings.

## Timeline

| Week | Stage | Result at the end of the week |
|---|---|---|
| 1 | 1. Advanced Git commands | rebase, stash, reflog without looking anything up |
| 2 | 2-3. Workflow and Pull Requests | a full PR with review and squash merge on a practice repo |
| 3 | 4. Merge conflicts | 5 different conflicts resolved with both merge and rebase |
| 4 | 5. Repo settings and permissions | PR template, CODEOWNERS, protected main |
| 5 | 6. Issues and Projects | a Project board with issues linked to PRs |
| 6 | 7. Actions and releases | CI as a required check and a first tagged release |

## Stage 1: Advanced Git commands

| Command | What it does | When you need it |
|---|---|---|
| `git switch -c feature/x` | create a new branch and move to it | start of any task |
| `git stash` / `git stash pop` | hide your work temporarily, then restore it | switching branches with unfinished work |
| `git rebase main` | replay your commits on top of the latest main | updating a branch before the PR |
| `git rebase -i HEAD~3` | edit or squash the last 3 commits | cleaning history before review |
| `git cherry-pick <sha>` | copy one commit to another branch | moving a hotfix to an older version |
| `git revert <sha>` | undo a commit by adding a new inverse commit | undoing something already merged to main |
| `git reflog` | log of every move you made | recovering lost work |
| `git push --force-with-lease` | safer force push | after a rebase on your own branch |
| `git bisect` | find the commit that introduced a bug | a bug appeared and you don't know when |

Two golden rules:
1. `revert` for shared branches, `reset` only for your own branch. Never rewrite history someone else works on.
2. Never use plain `git push --force`. Use `--force-with-lease` so you don't wipe a teammate's work.

Exercise: make a practice repo, make 5 random commits, squash 3 of them with `rebase -i`,
delete a branch by mistake, and bring it back with `reflog`.

## Stage 2: Branch strategy

GitHub Flow (right for most teams): one stable branch `main`, always deployable.
Every task gets a short-lived branch that is merged through a Pull Request.

Daily cycle:

    git switch main
    git pull
    git switch -c feature/login-page
    # work, small commits with clear messages
    git push -u origin feature/login-page
    # open a PR, get review, fix, merge, delete the branch

| Strategy | Idea | Fits |
|---|---|---|
| GitHub Flow | main + short feature branches | most teams, web and SaaS |
| Git Flow | main + develop + release + hotfix | versioned products like mobile apps |
| Trunk-Based | everyone merges to main daily with feature flags | experienced teams with strong automated tests |

Naming: branches `feature/...`, `fix/...`, `hotfix/...`, `chore/...`.
Commits use Conventional Commits: `feat: add login form`, `fix: handle empty email`.
A branch that lives more than 3 days will cause conflicts, so split big tasks into small PRs.

## Stage 3: Pull Requests and review

A good PR has:
- a title and description answering: what changed, why, how to test it
- `Closes #42` in the description so the issue closes itself on merge
- small size, under about 400 lines
- Draft PR status if the work isn't ready but you want early feedback

Tools inside GitHub: `@username` / `@org/team` mentions, line comments in the Files changed tab,
Suggested change (reviewer proposes code, author accepts with one click), Request review,
Review verdicts (Approve / Request changes / Comment), Issues, Discussions, Watch and Notifications.

| Merge method | Result | Use when |
|---|---|---|
| Squash and merge | all PR commits become one commit on main | default for most teams, clean history |
| Rebase and merge | commits are replayed as-is in a straight line | the commits themselves are clean and meaningful |
| Merge commit | keeps all commits plus a merge commit | you want the full branch history |

As a reviewer: respond within 24 hours, separate required comments from suggestions (prefix small ones with `nit:`),
and critique the code, not the person.

Exercise: open a PR on the practice repo, leave a line comment and a suggested change, accept it, squash merge.

## Stage 4: Merge conflicts

A conflict happens when two people edit the same lines. It is not an error, it is Git asking you a question.

    <<<<<<< HEAD
    code from the branch you are on
    =======
    code from the other branch
    >>>>>>> feature/login-page

Steps:
1. Update your branch: `git fetch origin`, then `git merge origin/main` (or `git rebase origin/main`).
2. `git status` lists the conflicted files.
3. Open each file, keep the right code (one side, the other, or both), delete the markers.
4. Run the project and the tests. Compiling is not proof it's correct.
5. `git add <file>` for each resolved file.
6. Finish: `git commit` for a merge, `git rebase --continue` for a rebase.

Emergency commands:

| Command | Effect |
|---|---|
| `git merge --abort` | cancel the merge, back to before it started |
| `git rebase --abort` | same for rebase |
| `git checkout --ours <file>` | take your version of the whole file |
| `git checkout --theirs <file>` | take the other version of the whole file |
| `git config --global rerere.enabled true` | Git remembers your resolutions and reuses them |

Careful: during a rebase `ours` and `theirs` are swapped. `ours` is the branch you rebase onto (like main), `theirs` is your work.

Tools: VS Code shows Accept Current / Accept Incoming / Accept Both buttons; GitHub has an editor for simple conflicts on the PR page.

Reduce conflicts at the source: small PRs, update from main daily, don't assign two tasks that touch the same files,
use one formatter (like Prettier), and the PR author resolves their own conflicts (asking the other author if unsure).

Exercise: make 2 branches from main, edit the same line differently, merge the first, then merge the second and resolve it.
Repeat with rebase instead of merge.

## Stage 5: Repo setup and permissions

Create an Organization, add people to Teams, and give permissions to teams, not individuals.

| Role | For | Can do |
|---|---|---|
| Read | followers outside the team | read and comment |
| Triage | QA or project manager | manage issues and PRs without writing code |
| Write | developers | push and merge |
| Maintain | tech lead | manage the repo except sensitive settings |
| Admin | you plus one backup person | everything |

Protect main (Settings, Rules, Rulesets or Branch protection rules):
- Require a pull request before merging (no direct pushes)
- Required approvals: at least 1, and 2 for sensitive areas
- Require status checks to pass before merging
- Require conversation resolution before merging
- Block force pushes and deletion
- Automatically delete head branches (general settings)

Files to add to the repo:

| File | Purpose |
|---|---|
| `README.md` | how to run the project |
| `CONTRIBUTING.md` | team rules for branches, commits, PRs |
| `.github/CODEOWNERS` | who owns each folder; GitHub requests their review automatically |
| `.github/pull_request_template.md` | fixed template for every PR description |
| `.github/ISSUE_TEMPLATE/` | templates for bug reports and feature requests |
| `.gitignore` | files that must not be committed |

CODEOWNERS example:

    *            @your-org/leads
    /frontend/   @your-org/frontend-team
    /api/        @your-org/backend-team

Security: enforce 2FA on the Organization, enable secret scanning and Dependabot,
and never put passwords or API keys in code.

## Stage 6: Issues and Projects

Every piece of work starts as an issue and ends as a linked PR, so you can see who is on what without asking.

- Issues: one per bug or task, with Labels (`bug`, `feature`, `priority: high`) and one Assignee
- Sub-issues: break a big task into smaller ones
- Milestones: group issues under a dated goal (release or sprint) with a progress bar
- Projects: Kanban board or table pulling PRs and issues from all repos.
  Suggested columns: Backlog, Ready, In progress, In review, Done
- Automation in Projects: when a PR merges, the issue moves to Done by itself

Weekly routine: review the board at the start of the week and assign issues,
check PRs open more than 2 days daily, close the milestone at sprint end.

Exercise: create a Project, add 5 issues with labels and assignees, close one via a PR containing `Closes #1`.

## Stage 7: GitHub Actions and releases

Actions run lint and tests on every PR, so you review logic and design while the machine catches the obvious errors.

`.github/workflows/ci.yml` for a Node project:

    name: CI
    on:
      pull_request:
      push:
        branches: [main]
    jobs:
      test:
        runs-on: ubuntu-latest
        steps:
          - uses: actions/checkout@v4
          - uses: actions/setup-node@v4
            with:
              node-version: 20
          - run: npm ci
          - run: npm run lint
          - run: npm test

After it runs once, add the job as a required status check in main's protection (Stage 5),
so no PR can merge while tests fail.

Learn in this order:
1. CI: lint and tests on every PR
2. Secrets: store keys in Settings, Secrets and variables, never in code
3. CD: auto-deploy to staging after merge to main
4. Releases and tags: `git tag v1.2.0`, then a GitHub Release with Generate release notes (built from PR titles)
5. Semantic Versioning: MAJOR.MINOR.PATCH. MAJOR breaks compatibility, MINOR adds a feature, PATCH fixes a bug

Useful tool: GitHub CLI (`gh`): `gh pr create`, `gh pr checkout 42`, `gh pr merge --squash`.

## Ready-made team rules (copy into CONTRIBUTING.md)

1. No direct push to main. Every change goes through a PR.
2. Every PR is linked to an issue and has a clear description.
3. At least one approval and a passing CI before any merge.
4. PRs under 400 lines; split larger ones.
5. Review within 24 working hours.
6. The PR author resolves conflicts and performs the merge.
7. Squash merge, and delete the branch afterwards.
8. Branch and commit naming follows the agreed convention.
9. No secrets in code.

## Learning resources

- GitHub Docs: the official reference for every setting above
- GitHub Skills: free interactive courses that run inside GitHub
- Pro Git: the free official Git book
- Learn Git Branching: an interactive game for understanding rebase and branches visually

Best final practice: run the full cycle for a week on a practice repo with two teammates before applying it to the real project.

## Progress

- [ ] Stage 1: Advanced Git commands
- [ ] Stage 2: Branch strategy
- [ ] Stage 3: Pull Requests and review
- [ ] Stage 4: Merge conflicts
- [ ] Stage 5: Repo settings and permissions
- [ ] Stage 6: Issues and Projects
- [ ] Stage 7: Actions and releases
