# BoSSS

## Workflow
The workflow of this repository is build arround one core principle: the master branch must be healthy. To achieve this, [merge trains](https://docs.gitlab.com/ee/ci/merge_request_pipelines/pipelines_for_merged_results/merge_trains/) 
and continuous testing are combined, utilizing a protected master branch. From the user's perspective this boils down to: Instead of pushing your code into the repository you share your work by submitting a Merge Request.
View the [CI/CD Documentation](https://docs.gitlab.com/ee/ci/introduction/index.html#how-gitlab-cicd-works)
for more detail.

### How to work with Gitlab
Before all, [clone the repository](https://help.github.com/en/github/creating-cloning-and-archiving-repositories/cloning-a-repository). 
Working with GitLab is straight forward:
1. Get the newest code: 
```console 
git pull origin master
```

2. Work on your code

3. Add your work to git: 
```console 
git add -A
```

4. Commit your work and choose a commit message that shortly describes your work: 
```console 
git commit -m "short descriptive message"
```

5. Share your work: 
```console 
git push ArbitraryBranchName
``` 

6. Create a Merge Request: Navigate to MergeRequests in the GitLab Project menu to create a request to merge `ArbitraryBranchName` into master branch. Select After your code has been successfully tested select `Add to Merge Train` to finalize your merge. 
 
That's it. 

7. The Merge Request fails: Remove Merge Conflicts and/or fix faulty code. Mov to step 3.

For detailed information visit [GitLab Documentation](https://docs.gitlab.com/ee/user/index.html). 