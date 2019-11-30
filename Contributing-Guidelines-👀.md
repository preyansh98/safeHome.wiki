# Contribution Guidelines
Please read the following before contributing any code!
To contribute a new feature, bug, or any patch follow the following steps:
***

- `git checkout master && git pull` to make sure you are on the latest commit on master
Branch out to a different branch named using your username and the new feature name: `git checkout -b [username]_[feature name].`
- When done working on the patch, build and run the tests locally to make sure that the patch will fail the CI.
Then push your branch to Github by doing `git push origin [branch name]`
- Create a new PR to master and make sure to assign yourself to the PR then ask for **_at least one reviewer_** to look at the code (preferably two!). Also, make sure to set the appropriate label, project, and milestone.
- If changes are requested, do the required changes locally then do `git push origin [branch name]` which will update the PR automatically and mark the resolved comments are resolved. Continue doing so until you get at least one approval.
- Merge the PR 🤩
- We will then run retrofits from master into dev branches accordingly!

Important Note: Please don't push directly to master :) 

Side tip: In your terminal, run `gitk` to view branch history if needed