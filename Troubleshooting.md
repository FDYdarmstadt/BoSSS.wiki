## Logon Failure

`FATAL: Failed to start gitlab-runner: The service did not start due to a logon failure.`

## FAQ

### Q1

When trying to push into the remote branch, the following error message is returned: 

`src refspec BRANCHNAME does not match any`

**Solution:** Push with 

`git push origin HEAD:BRANCHNAME`