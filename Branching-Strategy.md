# Strategy
![Diagram](https://github.com/haxxorsid/referralboard/blob/main/images/branching_strategy.png)

# Convention
- Pull requests related to user Stories are raised from branches with prefix `feature/`, so the name of the branch should be `feature/<some_name>`.
- Bug fixes PRs are raised from branches with prefix `bugfix/`, so the name of the branch should be `bugfix/<some_name>`.
- At the end of the sprint, the releases are created by forking current main branch with a prefix `release/`, so the sprint1 release will be found in the branch `release/sprint`.

# Protection rules
- Commits directly to `main` branch are not allowed.
- Release branches are also protected from direct commits, like `main` branch.
- Minimum 3 approvals are required to merge a PR.