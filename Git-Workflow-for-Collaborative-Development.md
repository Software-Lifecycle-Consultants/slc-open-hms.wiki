## Section 1: Clone, Create, and Push Changes

### 1. Clone the Repository: 
To begin, clone the hotel management system repository to your local machine using the following command:

`git clone https://github.com/Software-Lifecycle-Consultants/slc-open-hms.git`

### 2. Navigate to Project Folder: 
Move into the project directory using the cd command:

`cd hotel-management-system`

### 3. Create a Feature Branch: 
Create a new feature branch using a meaningful name (e.g., feature-navigation-bar):

`git branch feature-navigation-bar`

### 4. Move to Feature Branch:
Move to your newly created feature branch:

`git checkout feature-ui-framework`

### 5. Check Current Branch:
Verify the branch you're on using:

`git branch`

### 6. Make Changes:
Make necessary changes by adding and editing files. 

### 7. Check Changes Status: 
Check the status of your changes using:

`git status`

### 8. Stage Changes: 
Add the changes you want to commit: Use . to add all changes.  Use filename to add changes of a specific file.

`git add .`

`git add <filename>`

### 9. Restore Changes :
Restore necessary changes you do not want to commit. Use . to restore all changes.  Use filename to restore changes of a specific file.

`git restore .`

`git restore <filename>`

### 10. Commit Changes: 
Commit your changes with a descriptive comment.

`git commit -m "Comment about the commit"`

_Meaningful commit messages are essential in collaborative Git development, offering clarity, documentation, and communication among team members. They are mandatory to ensure codebase integrity, enforce best practices, and enhance accountability for changes made._

### 11. Push to Feature Branch:
To push your changes, first add the remote repository using:

`git remote add origin https://github.com/Software-Lifecycle-Consultants//slc-open-hms.git`

Then, push your changes to the feature branch:

`git push -u origin feature-ui-framework`

### 12. Fetch All New Branches and Changes:
Fetch all the newly created branches and changes from the remote repository:

`git fetch --all`

### 13. View All Branches:
View a list of all branches : 

`git git branch -a`

### 14. Switch between Branches:** Switch between branches with unstaged changes:

`git switch <branchname>`

### 15. Merge two Branches:
Merge the changes of another her branch to the current branch

`git merge <branchname>`

### 16. Delete a Branches: 
To delete a local branch: 

`git branch --delete <branchname>`

To delete a remote branch:

`git push origin --delete <branchname>`

### 17. Check Branch Existence : 
To retrieve a list of branches

`git ls-remote --heads origin`

### 18. Rename Files : 
`git mv old-file-name.ts new-file-name.ts`

## Section 2: Create a Pull Request and Merge

### 1. Merge Changes from `dev` Branch into Your Working Branch:

* Before creating a PR to the dev/feature branch, follow these steps to merge changes from the dev branch into your working branch:

   1. **Checkout the `dev` Branch:**
      First, switch to the `dev` branch to ensure you have the latest changes from the main development branch:

      ```bash
      git checkout dev
      ```

   2. **Pull the Latest Changes from `dev`:**
      Next, pull the latest changes from the remote `dev` branch to ensure your local `dev` branch is up to date:

      ```bash
      git pull origin dev
      ```

   3. **Checkout to Your Working Branch:**
      After updating the `dev` branch, switch back to your working branch where you want to merge the changes:

      ```bash
      git checkout your-working-branch
      ```

   4. **Merge `dev` into Your Working Branch:**
      Finally, merge the changes from the `dev` branch into your working branch using the `git merge` command:

      ```bash
      git merge dev
      ```

      This command will merge the changes from the `dev` branch into your current branch (`your-working-branch`). If there are any conflicts, you will need to resolve them before completing the merge.

   5. **Resolve Conflicts (if any):**
      If there are any merge conflicts, Git will notify you, and you'll need to resolve them manually. Open the conflicting files in your text editor, resolve the conflicts, and then stage the changes using `git add`. After resolving all conflicts, you can complete the merge by running `git merge --continue`.

   6. **Push Changes to Remote Repository:**
      Once the merge is complete and all conflicts are resolved, you can push the changes to the remote repository:

      ```bash
      git push origin your-working-branch
      ```

      This command will push the merged changes from your working branch to the remote repository.

### 2. Create a Pull Request:

* Visit the GitHub repository:  

* Create a pull request from your feature branch (e.g., feature-ui-framework) to the main branch.

* Compare the changes between the two branches.

* Click on "Create Pull Request."

### 3. Review and Merge Changes: 
Once the pull request is submitted, the project leads will review your changes. If approved, the changes will be merged into the main branch.


By following this guide, you'll be able to contribute effectively to the hotel management system project using Git's feature branch workflow.

## Related articles

1. [An Introduction to Version Control](https://git-scm.com/book/en/v2/Getting-Started-About-Version-Control): Learn the fundamental concepts of version control and how Git fits into modern software development.  

2. [About version control and Git](https://docs.github.com/en/get-started/using-git/about-git): Learn about the version control system, Git, and how it works with GitHub.  

3. [Git Merge vs. Rebase: Choosing the Right Strategy](https://www.atlassian.com/git/tutorials/merging-vs-rebasing): Understand the differences between merging and rebasing in Git and when to use each approach.  

4. [Mastering Git Branching Models](https://www.gitkraken.com/learn/git/best-practices/git-branch-strategy): Explore various Git branching strategies like Gitflow and GitHub Flow for efficient team collaboration. 

By referring to these related articles, you can further deepen your understanding of Git and related development practices.