TODO: explain that we use git and git hub

TODO: links to document folder in all_docs

TODO: links to helpful guides online (limit these, as they may change)

# Git Workflow
Our Git structure has several branches. The Develop branch is the default branch. Our tickets are all based off feature branches. For example, in the Tribe App project, if you are working on a ticket related to attributes, you will start from the feature/attributes-page branch. Your ticket will have a number. The naming convention is: [project abbreviation]-[ticket number]. Example TRIB-102. 

Steps to start your work:
* Before starting, update your local by syncing your fork and pulling all the changes to your local
* Switch to the relevant feature branch on your local
* Create a new branch for your work with the above naming convention: `git checkout -b TRIB-102`
* Do your work on this branch
* Push your changes to your fork (origin)
* On your fork on Github, submit a pull request (see below)

# How to pick up an issue ticket
Issues are Github's version of a ticket. You can find them directly on the repository under "issues", or you can view all issues in a project by going to the project view. 
* To pick up a ticket, you click on the issue and where it says "assign to self" in the right column, click and assign to yourself.
* Select "in progress" for the status under project in the right column.

If an issue does not exist for what you are working on, you can create one.
* Go to "issues" on the repository.
* Select "New Issue"
* Enter a meaningful title and description
* Assign to yourself in the right column
* Select "Submit new issue"
* Once the issue is created, Select the appropriate project in the right column and set the status appropriately.

# How to submit a pull request
It is good practice to keep your reviewer, other developers and your future self in mind when submitting commit messages and pull requests. Explain what your ticket accomplishes (changes, fixes, etc.). Explain any issues or noteworthy code. Make your comments meaningful for the next person that needs to understand them.
## Submit the pull request
* After you have pushed from your local to Github, go to your Github branch that you wish to submit
* Github should recognize you made changes and put a "Compare & pull request" button at the top of your screen. If you do not see this, first check that you did push your changes from your local to github. Then select "Contribute" and select "open pull request".
* **Important:** Check the base branch to make sure it is correct. By default, it will be "Develop", but if you branched off a feature branch, change it to that feature branch.
* Enter a title that begins with TRIB-###, where ### is your issue ticket number. The rest of the title should briefly state the main goal of the ticket. 
  Example: _TRIB-257: adds create user endpoint to UserAPIController_
* Enter a description that further explains you work. Summarize what you did. List any problems. List anything noteworthy. 
* When ready, select the "Create pull request" button.
* Immediately add a comment with a link to the issue ticket you were working on.
* In your issue ticket, update the status (right column under project) to "In Q/A"

## What happens next
* Automated CI/CD scripts will check your code for build issues and testing coverage. If these checks fail, address the issues in your local and push your changes on the same branch you submitted.
* An admin will link your pull request to the issue ticket. You will then see it on your issue ticket when viewing issues or the project view.
* A reviewer will go over you code. They will either request changes in the comments or merge your pull request into the base branch you selected above.
* If you need to address any change requests, you simply push your changes to your Github and they will automatically be added to your pull request.
