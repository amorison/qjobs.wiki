If you have cloned the repository with git, updating qjobs will be very easy
and you will be able to keep your potential modifications of the installation
script. Otherwise, you will have to [download a ZIP
again](https://github.com/amorison/qjobs/wiki/Update) and erase your previous
copy of qjobs. The following explanations assume you have a clone of the git
repository.

To update your repository, use the following command:

    git pull origin master

If everything went well, you should see at the very end of the output
a line which look like the following:

    7 files changed, 39 insertions(+), 24 deletions(-)

(where the number will vary depending on the state of your local and the remote
repositories). In this case, you just need to run the installation script to
update the installed version of qjobs: `./install.sh`.

However, as the installation script `install.sh` modify itself to keep your
installation settings (such as your favorite editor), a conflict may appear.
In this case, you will see the following at the end of the output:

    error: Your local changes to the following files would be overwritten by merge:
    install.sh
    Please, commit your changes or stash them before you can merge.
    Aborting

A simple way to deal with this little problem is to put away the annoying local
changes, apply the available updates, and then recover the local changes. This
is done with the following commands:

    git stash
    git merge FETCH_HEAD
    git stash pop

Finally, you just have to run the installation script to complete the update:
`./install.sh`. To satisfy your curiosity about the stashing process, here is
[a useful
link](https://git-scm.com/book/en/v2/Git-Tools-Stashing-and-Cleaning).
