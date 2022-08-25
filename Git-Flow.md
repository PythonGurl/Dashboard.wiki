When working on a new feature, we want to start from the `main` branch with no un-commited changes.  Then, we want to create a new branch:


`git checkout -b <feature-branch-name>`

Once we have made some changes that we want to push up to Github, we can do the following:

```
git add <filepath>
git commit -m "Commit message"
git push origin <feature-branch-name>
```

Then, create pull request (PR) for review.  Once the PR has been approved, merge the branch to main and delete the feature branch on Github.  Then switch to `main` locally and delete the feature branch locally:

```
git checkout main
git pull
git branch -d <feature-branch-name>
```

Now that we are on the `main` branch once again with no un-committed changes, we are ready to work on our next feature.