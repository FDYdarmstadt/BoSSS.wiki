# Testing

## Add a Test

After you have coded a test, you need to take care of 2 things to get it running on gitlab.
1. Add the project that includes the tests either to the InternalTestRunner project or the PublicTestRunner project. This step enables the InternalTestRunner to run your test. 
2. Specify your test as a job in the .yml files in the root directory of your repository. The jobs are split into two files "release.yml" and "debug.yml", seperating release and debug jobs. When you push your changes to GitLab, this step adds your Job to the CI/CD Pipeline and enables the GitLab Runner to run your test. 

## What is beeing tested?

If there is only a change in the internal/src folder of the repository, the internal Tests are triggered. Else, all tests are triggered.