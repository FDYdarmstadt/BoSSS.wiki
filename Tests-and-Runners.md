## What is beeing tested?

If there is only a change in the internal/src folder of the repository, the internal Tests are triggered. Else, all tests are triggered.

## Write a test
Utility to compare serial and mpi parallel runs.
![mpi-serial](uploads/d99231ed9ffe1ab8a31d650017afb365/mpi-serial.png)

Documentation of the internal test architecture: 
[TestArchitecture.pdf](uploads/f5ff907f64c442d7f15a9b0dea0f5acb/TestArchitecture.pdf)

## Add a Test

After you have coded a test, you need to take care of one thing to get it running on gitlab.
1. Add the project that includes the tests either to the InternalTestRunner project, the PublicTestRunner project or the ValidationTestRunner. This step enables the respective TestRunner to run your test. Every merge request creates the test jobs in its pipeline automatically by executing the TestRunners. If you want to generate the test manually, execute the respective TestRunner with the command `yaml`. For example, to generate an .yml file for the tests of the InternalTestRunner, call `.\InternalTestRunner.exe yaml`.
2. Optional: Specify your test as a job in the .yml files in the root directory of your repository, if you want to test special cases, e.g. serial vs. parallel. The jobs are split into two files "release.yml" and "debug.yml", seperating release and debug jobs. When you push your changes to GitLab, this step adds your Job to the CI/CD Pipeline and enables the GitLab Runner to run your test. 

## Add a GitLab Runner

A GitLab Runner is used to execute the tests/jobs defined in the .yml files in the root directory of this project. First, you have to install the runner on your local machine. Second, you have to register the runner to our GitLab repository.

**Requirements for targeted computer**: 
* If you use windows, include the command `bash` with your shell, by adding your *Git/bin* directory to your system path for example. This command enables execution of jobs on linux and windows. 
* A registered user FDY/JenkinsCI with the setting files, [MiniBatchProcessor.ServerConfig.json](uploads/cc53a499e3512002ff21a82b8288a8a3/MiniBatchProcessor.ServerConfig.json),
[MatlabConnectorConfig.json](uploads/7410c9634fb5fd5aa71a8b962dcada4b/MatlabConnectorConfig.json),
[BatchProcessorConfig.json](uploads/debbcc17e4ac7996f289d68685be7b8a/BatchProcessorConfig.json) 
in JenkinsCI's *.BoSSS* folder, e.g. *C:/Users/JenkinsCI/.BoSSS/etc*.
* The user FDY\JenkinsCI needs permission for `C:\Users\user\AppData\Local\FDY\BoSSS`.
* The runtime libraries, e.g. from a recent BoSSS installation. See our [handbook](https://github.com/FDYdarmstadt/BoSSS/releases/latest).
* Matlab or Octave.

**Local Installation**

For thorough information on installing a runner see [the GitLab documentation](https://docs.gitlab.com/runner/install/) and follow the steps. The runner should be installed using the user account **FDY\JenkinsCI**. Please ask Lauritz or Florian for the password. 

*Installation under Windows*

1. Create a folder somewhere in your system, e.g.: `C:\GitLab-Runner`.
2. Download the suitable binary [here](https://docs.gitlab.com/runner/install/bleeding-edge.html) and put it into the folder you created. Rename the binary to `gitlab-runner.exe`. 
3. Run an elevated command prompt, e.g. *PowerShell*.
4. Run service using user account (under directory created in step 1. from above, ex.: `C:\GitLab-Runner`)
```shell section
$ cd C:\GitLab-Runner
$ .\gitlab-runner.exe install --user FDY\JenkinsCI --password ENTER-PASSWORD
```
 See the troubleshooting sections in our [wiki](https://git.rwth-aachen.de/bosss1/experimental/-/wikis/Troubleshooting) and on [GitLab Docs](https://docs.gitlab.com/runner/install/windows.html#troubleshooting) if you encounter any errors during the Runner installation.


**Registration to GitLab and further configuration**

1. Register your Runner: `gitlab-runner register`. After you executed the command, you will be asked for specification. You can register the runner directly to this project or to the enclosing group. If you register the runner to the group, it runs pipelines of every contained project. The respective  **registration token and coordinator URL** are viewable in *Settings/CI/CD/Runners* of the project/group. When prompted, select a **shell executor**. Select appropriate tags for your runner in the next step.

| Tag           | Description   |
| ------------- |:-------------:| 
| 2cores        | Your runner can execute jobs on two cores. Needed for parallel tests.|
| 4cores     | Your runner can execute jobs on four cores. Needed for parallel tests.|
| C#7.0| C#7.0 is installed on your runner. Only needed for build jobs. Your shell must be able to use the command `msbuild`. (Add the directory of msbuild.exe in Visual Studio directory to your system path)|
| windows| System of runner.|
| linux| System of runner. |
| JenkinsCI| The runner is executed by user JenkinsCI|

2. Start the runner: `gitlab-runner start`. [Common Problems](https://git.rwth-aachen.de/bosss1/experimental/-/wikis/Troubleshooting).
3. Go to [Settings/CI/CD/Runners](https://git.rwth-aachen.de/bosss1/experimental/-/settings/ci_cd) of this project or of the enclosing group to further edit the runner. Make sure that *indicates whether this runner can pick jobs without tags* is checked.
4. [Further configure your runner](https://docs.gitlab.com/runner/configuration/), if required. In this step you can choose how many jobs/tests may be executed concurrently by modifying the .toml file in your gitlab-runner directory, for example.


