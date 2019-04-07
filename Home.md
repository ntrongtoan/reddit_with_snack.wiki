# Karuta wiki
## Git flow
##### Develop new feature
1. Checkout from develop
1. Naming branch `task/<issue-number>/<short-task-description>` (ex. `task/100/create-login-page`)
1. Create pull request
1. Edit name pull request `<issue-number> <short-task-description>`  (ex. `100 Create login page`. Multiple task: `100 101 102 Create login page`)
1. Select Git Tag: `Task`
1. To reviewer and waiting merged

##### Fix bug
1. Checkout from develop
1. Naming branch `fix/<issue-number>/<short-task-description>`
1. Create pull request
1. Edit name pull request `<issue-number> <short-task-description>`
3. Select Git Tag: `Fix`
4. To reviewer and waiting merged

##### Hot fix
1. Checkout from develop
1. Naming branch `hotfix/<short-task-description>`
1. Create pull request
1. Edit name pull request` <issue-number> <short-task-description>`
3. Select Git Tag: `Hotfix`
4. To reviewer and waiting merged

##### Pull request description
