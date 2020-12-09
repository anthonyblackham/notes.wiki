I needed to migrate some repositories and these were the steps I took.

- Transfer Repository in github settings
- change ownership history
- generate new repositories

My method isn't recommended and is destructive but since these are just personal repos nobody really followed it doesn't really matter here.

Step one Transfer:

transfer the repository in github settings and it sends you a link at the new account's email to accept the transfer

Step two Change Ownerhsip:

I created both repositories but wanted them under the same account and name so I used [this guide](https://www.adamdehaven.com/blog/update-commit-history-author-information-for-git-repository/#edit-all-history-using-a-git-filter-branch-script-danger-zone)

repo for the bash script:

[https://github.com/adamdehaven/change-git-author](https://github.com/adamdehaven/change-git-author)

Usage:

```
chmod +x changeauthor.sh
```

Clone the repo you want to change the author history of:

```
./changeauthor.sh --old-email oldemail@gmail.com --new-email newemail@users.noreply.github.com --new-name "newussername" --remote origin
```

Then you'll need to do it for each branch with git checkout branchname etc etc.

Step 3: Generate New Repositories.

Github itself will still retain the other party as a contributor even with a author change so you can create a new repo and mirror your old repo and it will remove the contributor so long as you've changed all the authorship of the commits.

For a Repository:

Create empty new repository

```
git clone --bare https://github.com/username/oldrepo.git
cd oldrepo.git/
git push --mirror https://github.com/username/newrepo.git
```

then you can delete the old repository.

If you want to retain the wiki that's treated as a separate repo and can be done the same way:

You can change the authorship as above

create a blank wiki page

```
git clone --bare https://github.com/username/oldrepo.wiki.git
cd oldrepo.wiki.git/
git push --mirror https://github.com/username/newrepo.wiki.git
```

then you can delete the old repository

