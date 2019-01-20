You are working with multiple people on the same code base. Each person has a copy of the code on their machines. We utilize Github as a "source of truth" for all other repositories. This means someone can commit to `origin/master` (i.e. the `master` branch on Github), making it necessary for you to apply those changes to your code before you commit your changes to `origin/master`. Here is a very common workflow that will be the majority of your Git interactions.

# Before beginning

You need to make sure that before you begin making any changes your code is up to date
- TortoiseGit > Fetch. This will pull down all code from GitHub but not merge it into your code
- TortoiseGit > Revision Graph. Analyze the graph to make sure `master` and `origin/master` are on the same blob

### If `master` and `origin/master` are on the same blob

Congratulations! There are no differences between the `master` branch on your machine and the `master` branch on GitHub.

### If `master` and `origin/master` are **NOT** on the same blob

This means there are differences between your `master` branch and the `master` branch on GitHub. You will need to merge the changes in `origin/master` to `master`
- TortoiseGit > SwitchTo / Checkout
  - Switch to > Branch: `master`
  - Click `OK`
- TortoiseGit > Merge
  - From > Branch: remotes/origin/master
  - Click `OK`
  - If there are errors, then your `master` branch does not share the same history as `origin/master`

# Ready to make changes to the code

Now you can make any changes to the code. Once you are finished, commit the changes to a new branch.
- TortoiseGit > Git Commit -> master
- Enable the `new branch` check box
- Name the branch something descriptive
- Write a message
  - The first line should be a maximum of 80 characters, The first word should be a verb like "Added", "Removed", "Fixed", etc...
  - The next line should be blank
  - Any other lines can be anything you'd like, these should describe WHY you made these changes
- Set the author to your name and email
- Add the changes using the check boxes. NOTE: Try to right-click every file to view the diff. This is to make sure you aren't adding anything unnecessary
- Click `Commit`
- Your changes are now on a separate branch.

## Try to merge changes to `master`

Because there are multiple people merging to `origin/master`, it is important that your code doesn't blow away any changes someone else has made. Git protects us from doing this but it requires manual intervention.

- Make sure `master` and `origin/master` are on the same blob as described in the [Before beginning](#before-beginning)
- TortoiseGit > Revision Graph. If there were changes merged from `origin/master` to `master`, you'll notice your branch does **not** extend the `master` path. Instead your branch shares an earlier commit with `master`
  - TortoiseGit > SwitchTo / Checkout
    - Switch to > Branch: `<your branch>`
    - Click `OK`
  - TortoiseGit > Rebase
    - Branch: <your branch>, Upstream: master. Git will try to commit your changes on top of the new changes from `master`
  - TortoiseGit > SwitchTo / Checkout
    - Switch to > Branch: `master`
    - Click `OK`
  - TortoiseGit > Merge
    - From > Branch: `<your branch>`
    - Click `OK`
  - TortoiseGit > Push
    - Local: `master`, Remote: `master`
    - Click `OK`
### **MERGE/REBASE CONFLICTS**

While rebasing `master` onto `<your branch>`, you may have a merge conflict because someone changed the same lines of code and pushed them to `origin/master` before you. Git stops rebasing and forces you to choose which changes to keep. Every file with a merge conflict will have a status of `Conflict`. Right-click each file and `edit conflicts`

- A window opens with 3 panes.
  - The left pane is `master`
  - The right pane is `<your branch>`
  - The bottom pane is the file after you've applied your changes.

It is recommended that you use the left and right panes to copy code. You can then add it to the bottom pane.

- When you're finished, place the cursor in the bottom pane and click `Save`
- `Mark as resolved`
- Exit the 3-way editor
- **Make sure the code still builds**
- NOTE: This is a good place to open the file in VS Code and double check your work
- The Rebase window will show the file as `modified`
- Click `Commit`
- TortoiseGit > Revision Graph. `master` should now have a path to `<your branch>`
- TortoiseGit > SwitchTo / Checkout
  - Switch to > Branch: `master`
  - Click `OK`
- TortoiseGit > Merge
  - From > Branch: `<your branch>`
  - Click `OK`
- TortoiseGit > Push
  - Local: `master`, Remote: `master`
  - Click `OK`