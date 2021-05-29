#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.IO](BoSSS_Foundation_IO.md 'BoSSS.Foundation.IO')
## SessionInfo Class
Stores information about a session.  
```csharp
public class SessionInfo :
BoSSS.Foundation.IO.ISessionInfo,
BoSSS.Foundation.IO.IDatabaseEntityInfo<BoSSS.Foundation.IO.ISessionInfo>,
System.IEquatable<BoSSS.Foundation.IO.ISessionInfo>,
System.IDisposable
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; SessionInfo  

Implements [ISessionInfo](ISessionInfo.md 'BoSSS.Foundation.IO.ISessionInfo'), [BoSSS.Foundation.IO.IDatabaseEntityInfo&lt;](IDatabaseEntityInfo_T_.md 'BoSSS.Foundation.IO.IDatabaseEntityInfo&lt;T&gt;')[ISessionInfo](ISessionInfo.md 'BoSSS.Foundation.IO.ISessionInfo')[&gt;](IDatabaseEntityInfo_T_.md 'BoSSS.Foundation.IO.IDatabaseEntityInfo&lt;T&gt;'), [System.IEquatable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.IEquatable-1 'System.IEquatable`1')[ISessionInfo](ISessionInfo.md 'BoSSS.Foundation.IO.ISessionInfo')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.IEquatable-1 'System.IEquatable`1'), [System.IDisposable](https://docs.microsoft.com/en-us/dotnet/api/System.IDisposable 'System.IDisposable')  

| Constructors | |
| :--- | :--- |
| [SessionInfo(Guid, IDatabaseInfo)](SessionInfo__ctor_FEGKKPZtkCdm8RZQq2Jnsg.md 'BoSSS.Foundation.IO.SessionInfo.SessionInfo(System.Guid, BoSSS.Foundation.IO.IDatabaseInfo)') | Creates a new instance of SessionInfo.<br/> |

| Fields | |
| :--- | :--- |
| [m_ComputeNodeNames](SessionInfo_m_ComputeNodeNames.md 'BoSSS.Foundation.IO.SessionInfo.m_ComputeNodeNames') | [ComputeNodeNames](SessionInfo_ComputeNodeNames.md 'BoSSS.Foundation.IO.SessionInfo.ComputeNodeNames') |
| [NOT_TERMINATED_TAG](SessionInfo_NOT_TERMINATED_TAG.md 'BoSSS.Foundation.IO.SessionInfo.NOT_TERMINATED_TAG') | Tag to mark crashed **and** currently running sessions in the database.<br/>It (should be) automatically added to each session at startup<br/>and removed if the application terminates correctly, i.e. without exceptions or such stuff, you know.<br/> |
| [SOLVER_ERROR](SessionInfo_SOLVER_ERROR.md 'BoSSS.Foundation.IO.SessionInfo.SOLVER_ERROR') | Tag to mark sessions in which <br/> |
| [WorkingDirectory](SessionInfo_WorkingDirectory.md 'BoSSS.Foundation.IO.SessionInfo.WorkingDirectory') | Directory in which the solver was executed<br/> |

| Properties | |
| :--- | :--- |
| [ComputeNodeNames](SessionInfo_ComputeNodeNames.md 'BoSSS.Foundation.IO.SessionInfo.ComputeNodeNames') | Names of compute nodes on which the session is running; Index: MPI<br/>rank index in the MPI_COMM_WORLD communicator;<br/> |
| [CreationTime](SessionInfo_CreationTime.md 'BoSSS.Foundation.IO.SessionInfo.CreationTime') | The time when the represented entity has been created.<br/> |
| [Database](SessionInfo_Database.md 'BoSSS.Foundation.IO.SessionInfo.Database') | The database where this info object is located.<br/> |
| [DeployPath](SessionInfo_DeployPath.md 'BoSSS.Foundation.IO.SessionInfo.DeployPath') | path to deploy dir<br/> |
| [Description](SessionInfo_Description.md 'BoSSS.Foundation.IO.SessionInfo.Description') | Description for the session. Changing this value causes an <br/>immediate IO operation.<br/> |
| [ID](SessionInfo_ID.md 'BoSSS.Foundation.IO.SessionInfo.ID') | Unique identifier of the session.<br/> |
| [KeysAndQueries](SessionInfo_KeysAndQueries.md 'BoSSS.Foundation.IO.SessionInfo.KeysAndQueries') | see [KeysAndQueries](ISessionInfo_KeysAndQueries.md 'BoSSS.Foundation.IO.ISessionInfo.KeysAndQueries') |
| [MasterGitCommit](SessionInfo_MasterGitCommit.md 'BoSSS.Foundation.IO.SessionInfo.MasterGitCommit') | the git commit hash of the master branch<br/> |
| [Name](SessionInfo_Name.md 'BoSSS.Foundation.IO.SessionInfo.Name') | The name of the session.<br/> |
| [ProjectName](SessionInfo_ProjectName.md 'BoSSS.Foundation.IO.SessionInfo.ProjectName') | Associates this session with a project.  Changing this value causes<br/>an  immediate IO operation.<br/> |
| [RestartedFrom](SessionInfo_RestartedFrom.md 'BoSSS.Foundation.IO.SessionInfo.RestartedFrom') | The session ID this session has been restarted from.<br/> |
| [SuccessfulTermination](SessionInfo_SuccessfulTermination.md 'BoSSS.Foundation.IO.SessionInfo.SuccessfulTermination') | If true, the session was successful terminated; if not it is either running, or the simulation may has crashed.<br/> |
| [Tags](SessionInfo_Tags.md 'BoSSS.Foundation.IO.SessionInfo.Tags') | A collection of tags for this session.<br/> |
| [Timesteps](SessionInfo_Timesteps.md 'BoSSS.Foundation.IO.SessionInfo.Timesteps') | All the time-steps of this session.<br/> |
| [WriteTime](SessionInfo_WriteTime.md 'BoSSS.Foundation.IO.SessionInfo.WriteTime') | The time when this object has been written to disc.<br/> |

| Methods | |
| :--- | :--- |
| [AddTag(string)](SessionInfo_AddTag_WFQUDCYjyvBMyQ3xG++L_g.md 'BoSSS.Foundation.IO.SessionInfo.AddTag(string)') | Adds a string to [Tags](SessionInfo_Tags.md 'BoSSS.Foundation.IO.SessionInfo.Tags'), if not already contained<br/> |
| [CopyFor(IDatabaseInfo)](SessionInfo_CopyFor_UeFX_fbtJz3bTm1DpKqbkQ.md 'BoSSS.Foundation.IO.SessionInfo.CopyFor(BoSSS.Foundation.IO.IDatabaseInfo)') | Copies this IDatabaseObjectInfo object for storage in a different database.<br/> |
| [Dispose()](SessionInfo_Dispose().md 'BoSSS.Foundation.IO.SessionInfo.Dispose()') | Dispo.<br/> |
| [Equals(ISessionInfo)](SessionInfo_Equals_iwlUGxAvK5r+Ze07awHS7A.md 'BoSSS.Foundation.IO.SessionInfo.Equals(BoSSS.Foundation.IO.ISessionInfo)') | Compares this session to another.<br/> |
| [GetGrids()](SessionInfo_GetGrids().md 'BoSSS.Foundation.IO.SessionInfo.GetGrids()') | Returns all the grids used in this session<br/> |
| [RemoveTimestep(Guid)](SessionInfo_RemoveTimestep_6AFM2qnz16e+WvVC1hGo7A.md 'BoSSS.Foundation.IO.SessionInfo.RemoveTimestep(System.Guid)') | added to support deleting time-steps form a session during computation<br/>(e.g. one wants to save only every 10000th time-step, but still have the latest 3 available for BDF-restart)<br/> |
| [Save()](SessionInfo_Save().md 'BoSSS.Foundation.IO.SessionInfo.Save()') | Saves the current state of this object to the associated<br/>[Database](SessionInfo_Database.md 'BoSSS.Foundation.IO.SessionInfo.Database').<br/> |
| [ToString()](SessionInfo_ToString().md 'BoSSS.Foundation.IO.SessionInfo.ToString()') | Creates a string representation of this object.<br/> |
