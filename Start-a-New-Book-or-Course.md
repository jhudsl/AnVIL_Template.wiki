Adapted from the [OTTR wiki](https://github.com/jhudsl/OTTR_Template/wiki)

### Create a repository from this template

In the upper right of the [landing page for this repository](https://github.com/jhudsl/OTTR_Template/tree/1.8), click the green `Use this template` button and follow the steps to set up your course's GitHub repository.

<br>
![Where is the `Use this template` button?](https://raw.githubusercontent.com/jhudsl/AnVIL_Template/main/resources/screenshots/use-this-template.png)
<br><br>

Upon creating your repository, issues for getting your course started will be automatically filed in your repository. Go to `Issues` and you can follow them along to get set up. 


### Follow the [OTTR setup guide](https://github.com/jhudsl/OTTR_Template/wiki/Start-a-new-course)

Follow the steps in the OTTR guide to set up your book or course, including enrolling your repository to receive updates from OTTR.


### Enroll your repository for AnVIL updates

In addition to receiving updates from OTTR, you can receive updates from this AnVIL_Template repository.  By enrolling for updates you can make sure your book or course always has the latest version of any AnVIL-specific styling and customizations.  This helps maintain a consistent look and feel across all AnVIL books and courses, and enables you to make use of updated workflows.

Whenever this repository has a new release, a pull request will be filed automatically to any downstream repositories that have registered for updates from this template.  You can then incorporate the updates (or not) at your convenience.

To enroll in these automatic update pull requests, the new course's repository name will need to be added to this file in the original template

1. Go to the [`.github/sync.yml`](https://github.com/jhudsl/AnVIL_Template/edit/main/.github/sync.yml) of the AnVIL_Template repository.
1. Add your repository's name where it says `#NEW REPO HERE#`, being careful to indent the same amount as the other repositories listed.  
<br>![](https://raw.githubusercontent.com/jhudsl/AnVIL_Template/main/resources/screenshots/add-repo.png)<br>  
1. Choose `Create a new branch for this commit and start a pull request.` Name the branch what you like.  
<br>![](https://raw.githubusercontent.com/jhudsl/AnVIL_Template/main/resources/screenshots/commit-change.png)<br>  
1. Name the commit `Add new repository to sync`
1. Click `Propose changes`.
1. [See this guide](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/creating-a-pull-request-from-a-fork) for any questions you have about creating a pull request from your forked repository.
1. Write a short pull request description describing that you are adding a new repository to the sync.yml file.
1. Click `Create Pull Request`

If your new book or course doesn't need some of these files or you find the automatic updates bothersome, you can feel free to use [this guide](https://github.com/marketplace/actions/repo-file-sync-action#sync-the-same-files-to-multiple-repositories) to tailor which files you want updates for.