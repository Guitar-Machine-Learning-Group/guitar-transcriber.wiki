
Git and GitHub: How it Works
====================================

### Setting up guitar-transcriber

1.  Set up your Git configuration settings.

        $ git config --global user.name "First-name Last-name"
        $ git config --global user.email "your-email@example.com"

    You may omit the `--global` switch if you wish. Make sure to read up on the differences between global and non-global git configuration, though. Thanks.

2.  Visit the [guitar-transcriber GitHub repository](https://github.com/Guitar-Machine-Learning-Group/guitar-transcriber)\_ and press “Fork”. This will create a clone of the repository for your GitHub account.

3.  From your fork, copy the URL that allows you to access it using SSH. In the terminal, navigate to your intended local development directory, and run the following command using the URL you just copied.

        $ git clone git@github.com:YOUR_GIT_USERNAME/guitar-transcriber.git

    This will create a new local "guitar-transcriber" folder with a copy of your repository.

4.  Next, create a "remote" to the master repository of guitar-transcriber upstream. This will be used to keep your local copy up to date.

        $ git remote add upstream git://github.com/Guitar-Machine-Learning-Group/guitar-transcriber.git

    Note the remote origin should point to the SSH URL you cloned with. If this URL contains “https”, then you have not cloned using SSH. Run the following command to change it to the URL used when cloning.

        $ git remote set-url origin git@github.com:YOUR_GIT_USERNAME/guitar-transcriber.git

5.  Make sure the remote was added. The following command should output "upstream" and "origin".

        $ git remote -v

### Development Workflow

The steps involved until your code ends up in the main guitar-transcriber repository are the following:

1.  Create and switch to a feature branch based on up to date local master branch

        $ git branch test-rnn
        $ git checkout test-rnn

2.  Modify the files with the changes you want to implement. To check which files you've modified, as well as view your changes, use:

        $ git status
        $ git diff

3.  Commit your changes on your feature branch

        $ git add path/to/file.py
        # Or "git add ."
        $ git commit -m "Testing RNN on file.py"

4.  Repeat Steps 2 & 3 until you are satisfied with your work and want to contribute to the main guitar-transcriber repository.

5.  Before setting up a review request, make sure your issue and master branches are up to date (see section below), making sure the change-sets you just pulled in do not affect your code.

6.  Ready to submit? Push your branch to your personal guitar-transcriber fork:

        $ git push origin test-rnn

7.  Go to your GitHub fork and change to your issue branch. You should see the button "Pull Request" and what testing was performed.

8.  Click "Create Pull Request" and you can merge your pull request on remote guitar-transcriber repository!

### Keeping Your Local Code Up-To-Date

Also note the dashed arrow coming from the main ("upstream") guitar-transcriber Git repository and pointing to your local clone of your personal guitar-transcriber Github fork. This arrow represents interaction you have to do to keep up-to-date with the authoritative guitar-transcriber repository, which is constantly being updated by other developers.

This subsection describes the steps you need to take to make sure your local repository is up-to-date. Generally, your `master` branch should mirror the contents of `upstream/master`, the master branch of the main guitar-transcriber repository. Remember that **you should be doing all development on local feature branches, NOT your local master branch**! This makes merging as painless as possible.

If this sounds too confusing for you, don't worry, we are here to help.

1.  Make sure you have already set up your "upstream" remote.

2.  Switch to your local `master` branch.

        $ git checkout master

3.  Update the current local branch with the `master` branch of the `upstream` repository.

        $ git pull upstream master

    Note: if you've followed our advice and done your development only on feature branches, this step shouldn't produce any merge errors!

4.  If you're currently working on a feature branch, switch back to that branch and merge the new changes in. This step might require some manual merging.

        $ git checkout test-rnn
        $ git merge master

Rather than running `git merge master`, you may want to *rebase* to HEAD of `upstream/master` instead, by running the following:

    $ git rebase upstream/master

ref: https://github.com/bzhou26/Markus/wiki/GitHowTo
