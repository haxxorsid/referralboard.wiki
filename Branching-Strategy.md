# Strategy
![image](https://user-images.githubusercontent.com/13928803/156826475-7279881c-5466-4e6b-81c1-c555364714d8.png)

# Convention
- Pull requests related to user Stories are raised from branches with prefix `feature/`, so the name of the branch should be `feature/<some_name>`.
- Bug fixes PRs are raised from branches with prefix `bugfix/`, so the name of the branch should be `bugfix/<some_name>`.
- At the end of the sprint, the releases are created by forking current main branch with a prefix `release/`, so the sprint1 release will be found in the branch `release/sprint`.

# Protection rules
- Commits directly to `main` branch are not allowed.
- Release branches are also protected from direct commits, like `main` branch.
- These are rules applied overall:
![Screenshot 2022-03-07 182157](https://user-images.githubusercontent.com/13928803/157134950-5a1d1be2-b6c5-41a9-a59b-c7a46bf10df5.jpg)
