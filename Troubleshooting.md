## Logon Failure

**under Windows**

```shell session
$ C:\GitLab-Runner> .\gitlab-runner.exe start
FATAL: Failed to start gitlab-runner: The service did not start due to a logon failure.
```

This error can occur when the user (**FDY\JenkinsCI**) used to execute the service doesn’t have the `SeServiceLogonRight` permission. In such case you need to add this permission following these steps:

1. Go to *Control Panel* > *System and Security* > *Administrative Tools*,
2. open the *Local Security Policy* tool as administrator,
3. chose the *Security Settings* > *Local Policies* > *User Rights Assignment* on the list on the left,
4. open the *Log on as a service* on the list on the right,
5. click on the *Add User or Group…* button,
6. add the user (**FDY\JenkinsCI**) and apply the settings.

The command `gitlab-runner start` should finish without failures and the service should be started properly. For further information see [the troubleshoot section on GitLab Docs] (https://docs.gitlab.com/runner/faq/README.html#the-service-did-not-start-due-to-a-logon-failure-error-when-starting-service)


## FAQ

### Q1

When trying to push into the remote branch, the following error message is returned: 

`src refspec BRANCHNAME does not match any`

**Solution:** Push with 

`git push origin HEAD:BRANCHNAME`