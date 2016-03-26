So we have migrated S-WiFi's project repo from [alick/S-WiFi] to [S-WiFi/S-WiFi]. And now [alick/S-WiFi] is a fork of [S-WiFi/S-WiFi]. Below are the steps to migrate your configurations to reflect the change.

1. Fork [S-WiFi/S-WiFi] to your own namespace on GitHub (something like `your_github_id/S-WiFi`) by clicking the "Fork" button at the top-right corner of new repo url.
1. Update the remote repo urls in your local development environment (e.g. your Ubuntu virtual machine). Below is how to do it on the command line. (Texts beginning with `#` are comments.)

        cd your_local_project_directory  # Change into the project directory in the local development environment
        git remote rename origin alick   # Let 'alick' point to the old repo url [alick/S-WiFi]
        # Let 'upstream' point to the new repo
        git remote add upstream git@github.com:S-WiFi/S-WiFi.git
        # Let your_github_id point to your fork of the project
        git remote add your_github_id git@github.com:your_github_id/S-WiFi.git
        # Fetch all remotes
        git remote update
        # Back to your local copy of the master branch.
        # NOTE: commit your local changes in some other branch first! Otherwise they will be lost!
        git checkout master
        # Let your local master be sync with the upstream version.
        # The following command will ignore your local commits on master if any!
        # If you do have local commits on master (This is a bad idea BTW), you want to use instead
        # `git rebase upstream/master`. This could be dangerous so avoid it if possible.
        git reset --hard upstream/master
1. Now the configuration updates are done. Below are daily workflow with two (or more) remotes.

        # Create a new branch for your development target based on master.
        git branch my_fancy_feature master
        # Change to the new branch.
        git checkout my_fancy_feature
        # Now edit files, and test.
        # If tests are OK, commit your changes.
        git commit -a
        # Push out local commits to GitHub remote (the one under your_github_id).
        # If this is the first push of the brand new branch, use
        git push -u origin my_fancy_feature
        # Now in GitHub web interface, create a PR (pull request).
        # Once the PR is merged and the target is done, you can safely remove it.
        git branch -d my_fancy_feature
        # Also remove the copy on GitHub remote. (Don't miss out the leading colon!)
        git push origin :my_fancy_feature
        # Time to have fun.



[alick/S-WiFi]: https://github.com/alick/S-WiFi/
[S-WiFi/S-WiFi]: https://github.com/S-WiFi/S-WiFi/