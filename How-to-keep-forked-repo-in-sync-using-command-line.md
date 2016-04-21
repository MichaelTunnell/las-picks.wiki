### How to keep forked repo in sync using command line

#### Initial setup (one time only)
Fork las-picks using GitHub web interface

Clone your forked repo to the workstation (requires ssh keys)
```
git clone git@github.com:YOUR_GITHUB_USER_NAME/las-picks.git
```
Add MichaelTunnell repo as upstream
```
git remote add upstream https://github.com/MichaelTunnell/las-picks
```

#### Contributing (repeat as needed)

Bring your repo up-to-date
```
git fetch upstream
git rebase upstream/master
```
Work on the changes

Push changes to your GitHub repo
```
git push origin
```

Create Pull Request (PR) using the GitHub web interface