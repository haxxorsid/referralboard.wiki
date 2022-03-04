## Setting up Project board
We create a new project board every sprint - with 4 columns: Backlog (no automation), To Do, In Progress, Done.
### Columns
![columns](https://user-images.githubusercontent.com/13928803/156819976-185eb9f7-6c63-4034-9038-b9927c21f74c.jpeg)

### Automation
All columns has an automation in place - except Backlog.
![merge_from_ofoct](https://user-images.githubusercontent.com/13928803/156820213-4ca1cc79-242b-4958-bd3b-47601165b87e.jpg)

### Description
We document the board by naming it properly and with a date of last date of the sprint.
![sprint_description](https://user-images.githubusercontent.com/13928803/156820510-b3e47a21-8c19-4dde-8bdf-1f95173cb2e7.jpg)


## Labels
We are using these labels:
- `user-story`
- `epic`
- `bug`, `bugfix`
- `test`
- `frontend`
- `backend`
- `documentation`
- `planning`
-  `sprint1`, `sprint2`, `sprint3`, `sprint4`
- `easy`, `medium`, `hard`

You can read their descriptions [here](https://github.com/haxxorsid/referralboard/issues/labels).

## Creating Issues
We are utilizing [issue templates](https://docs.github.com/en/communities/using-templates-to-encourage-useful-issues-and-pull-requests/configuring-issue-templates-for-your-repository) to create issues (bugs, user-stories, epics). Sprint board of the current sprint is assigned as the Project.
- **Bug** - Description, Steps to reproduce, Expected Behavior, Screenshots, Device information, Additional context, Label=`bug`. Additional labels like `frontend`, `backend`, `easy`/`medium`/`hard`, `sprintN` are assigned to them.
- **Epic** - Description, User stories, Label=`epic`. No additional labels are assigned. No project is assigned.
- **User story** - Description, Acceptance criteria, Label=`user-story`. Additional labels like `frontend`, `backend`, `documentation`, `planning`, `development`, `easy`/`medium`/`hard`, `sprintN` are assigned to them. Project of specific sprint is assigned.




