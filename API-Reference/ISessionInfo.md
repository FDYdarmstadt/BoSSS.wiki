#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.IO](BoSSS_Foundation_IO.md 'BoSSS.Foundation.IO')
## ISessionInfo Interface
Provides basic information about a session.  
```csharp
public interface ISessionInfo :
BoSSS.Foundation.IO.IDatabaseEntityInfo<BoSSS.Foundation.IO.ISessionInfo>,
System.IEquatable<BoSSS.Foundation.IO.ISessionInfo>,
System.IDisposable
```

Derived  
&#8627; [SessionInfo](SessionInfo.md 'BoSSS.Foundation.IO.SessionInfo')  
&#8627; [SessionProxy](SessionProxy.md 'BoSSS.Foundation.IO.SessionProxy')  
&#8627; [NullSessionInfo](SessionProxy_NullSessionInfo.md 'BoSSS.Foundation.IO.SessionProxy.NullSessionInfo')  

Implements [BoSSS.Foundation.IO.IDatabaseEntityInfo&lt;](IDatabaseEntityInfo_T_.md 'BoSSS.Foundation.IO.IDatabaseEntityInfo&lt;T&gt;')[ISessionInfo](ISessionInfo.md 'BoSSS.Foundation.IO.ISessionInfo')[&gt;](IDatabaseEntityInfo_T_.md 'BoSSS.Foundation.IO.IDatabaseEntityInfo&lt;T&gt;'), [System.IEquatable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.IEquatable-1 'System.IEquatable`1')[ISessionInfo](ISessionInfo.md 'BoSSS.Foundation.IO.ISessionInfo')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.IEquatable-1 'System.IEquatable`1'), [System.IDisposable](https://docs.microsoft.com/en-us/dotnet/api/System.IDisposable 'System.IDisposable')  

| Properties | |
| :--- | :--- |
| [ComputeNodeNames](ISessionInfo_ComputeNodeNames.md 'BoSSS.Foundation.IO.ISessionInfo.ComputeNodeNames') | Names of compute nodes on which the session is running; Index: MPI rank index in the<br/>MPI_COMM_WORLD communicator;<br/> |
| [DeployPath](ISessionInfo_DeployPath.md 'BoSSS.Foundation.IO.ISessionInfo.DeployPath') | path to deploy directory (at the machine at which the session has been computed)<br/> |
| [Description](ISessionInfo_Description.md 'BoSSS.Foundation.IO.ISessionInfo.Description') | A description of the session. Can be more detailed than the name.<br/> |
| [KeysAndQueries](ISessionInfo_KeysAndQueries.md 'BoSSS.Foundation.IO.ISessionInfo.KeysAndQueries') | Keys (DG degree, various settings like timestepping scheme, also the queries) and the corresponding values.<br/> |
| [MasterGitCommit](ISessionInfo_MasterGitCommit.md 'BoSSS.Foundation.IO.ISessionInfo.MasterGitCommit') | the git commit hash of the master branch<br/> |
| [ProjectName](ISessionInfo_ProjectName.md 'BoSSS.Foundation.IO.ISessionInfo.ProjectName') | Associates this session with a project<br/> |
| [RestartedFrom](ISessionInfo_RestartedFrom.md 'BoSSS.Foundation.IO.ISessionInfo.RestartedFrom') | The session ID this session has been restarted from.<br/> |
| [SuccessfulTermination](ISessionInfo_SuccessfulTermination.md 'BoSSS.Foundation.IO.ISessionInfo.SuccessfulTermination') | If true, the session was successful terminated; if not it is either running, or the simulation may has crashed.<br/> |
| [Tags](ISessionInfo_Tags.md 'BoSSS.Foundation.IO.ISessionInfo.Tags') | A collection of tags for this session.<br/> |
| [Timesteps](ISessionInfo_Timesteps.md 'BoSSS.Foundation.IO.ISessionInfo.Timesteps') | All the time-steps of this session.<br/> |

| Methods | |
| :--- | :--- |
| [GetGrids()](ISessionInfo_GetGrids().md 'BoSSS.Foundation.IO.ISessionInfo.GetGrids()') | Returns all the grids used in this session<br/> |
