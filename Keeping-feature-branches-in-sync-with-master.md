We need to make sure we regularly merge master into our feature branches, to prevent the branches from diverging too far and creating a very difficult merge in the future.

There are many ways we could do this. We have chosen to use pull requests, so that we can more easily track the changes and review the merges.

The basic process is, for example for branch `feature-x` in sprint A17S4:

```
# Bring both branches up to date
git switch feature-x
git pull -p
git switch master
git pull -p
# Create the PR branch
git switch -c chore/merge-master-to-feature-x-A17S4
# Open the PR, basing it on feature-x branch
hub pull-request -op -M A17S4 -b feature-x
```

We do this, once per sprint:
* for each epic feature branch
* in reverse, from beta to master during beta phase
* for staging branches on website repositories
