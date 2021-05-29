#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.IO](BoSSS_Foundation_IO.md 'BoSSS.Foundation.IO')
## SessionProxy Class
A proxy for [SessionInfo](SessionInfo.md 'BoSSS.Foundation.IO.SessionInfo') objects that allows for lazy  
loading  
```csharp
public class SessionProxy :
BoSSS.Foundation.IO.ISessionInfo,
BoSSS.Foundation.IO.IDatabaseEntityInfo<BoSSS.Foundation.IO.ISessionInfo>,
System.IEquatable<BoSSS.Foundation.IO.ISessionInfo>,
System.IDisposable
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; SessionProxy  

Implements [ISessionInfo](ISessionInfo.md 'BoSSS.Foundation.IO.ISessionInfo'), [BoSSS.Foundation.IO.IDatabaseEntityInfo&lt;](IDatabaseEntityInfo_T_.md 'BoSSS.Foundation.IO.IDatabaseEntityInfo&lt;T&gt;')[ISessionInfo](ISessionInfo.md 'BoSSS.Foundation.IO.ISessionInfo')[&gt;](IDatabaseEntityInfo_T_.md 'BoSSS.Foundation.IO.IDatabaseEntityInfo&lt;T&gt;'), [System.IEquatable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.IEquatable-1 'System.IEquatable`1')[ISessionInfo](ISessionInfo.md 'BoSSS.Foundation.IO.ISessionInfo')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.IEquatable-1 'System.IEquatable`1'), [System.IDisposable](https://docs.microsoft.com/en-us/dotnet/api/System.IDisposable 'System.IDisposable')  

| Constructors | |
| :--- | :--- |
| [SessionProxy(Guid, IDatabaseInfo)](SessionProxy__ctor_4Z2RF9J2SonUqc2SwE_f0g.md 'BoSSS.Foundation.IO.SessionProxy.SessionProxy(System.Guid, BoSSS.Foundation.IO.IDatabaseInfo)') | Constructs a proxy for the session with id<br/>[sessionID](SessionProxy__ctor_4Z2RF9J2SonUqc2SwE_f0g.md#BoSSS_Foundation_IO_SessionProxy_SessionProxy(System_Guid_BoSSS_Foundation_IO_IDatabaseInfo)_sessionID 'BoSSS.Foundation.IO.SessionProxy.SessionProxy(System.Guid, BoSSS.Foundation.IO.IDatabaseInfo).sessionID') within the given<br/>[database](SessionProxy__ctor_4Z2RF9J2SonUqc2SwE_f0g.md#BoSSS_Foundation_IO_SessionProxy_SessionProxy(System_Guid_BoSSS_Foundation_IO_IDatabaseInfo)_database 'BoSSS.Foundation.IO.SessionProxy.SessionProxy(System.Guid, BoSSS.Foundation.IO.IDatabaseInfo).database') |

| Fields | |
| :--- | :--- |
| [realSessionInfo](SessionProxy_realSessionInfo.md 'BoSSS.Foundation.IO.SessionProxy.realSessionInfo') | The real session reflected by this object<br/> |

| Properties | |
| :--- | :--- |
| [ComputeNodeNames](SessionProxy_ComputeNodeNames.md 'BoSSS.Foundation.IO.SessionProxy.ComputeNodeNames') | See [ComputeNodeNames](SessionInfo_ComputeNodeNames.md 'BoSSS.Foundation.IO.SessionInfo.ComputeNodeNames') |
| [CreationTime](SessionProxy_CreationTime.md 'BoSSS.Foundation.IO.SessionProxy.CreationTime') | See [CreationTime](SessionInfo_CreationTime.md 'BoSSS.Foundation.IO.SessionInfo.CreationTime') |
| [Database](SessionProxy_Database.md 'BoSSS.Foundation.IO.SessionProxy.Database') | The associated database<br/> |
| [DeployPath](SessionProxy_DeployPath.md 'BoSSS.Foundation.IO.SessionProxy.DeployPath') |  |
| [Description](SessionProxy_Description.md 'BoSSS.Foundation.IO.SessionProxy.Description') | See [Description](SessionInfo_Description.md 'BoSSS.Foundation.IO.SessionInfo.Description') |
| [ID](SessionProxy_ID.md 'BoSSS.Foundation.IO.SessionProxy.ID') | The id of the session<br/> |
| [KeysAndQueries](SessionProxy_KeysAndQueries.md 'BoSSS.Foundation.IO.SessionProxy.KeysAndQueries') | see [KeysAndQueries](ISessionInfo_KeysAndQueries.md 'BoSSS.Foundation.IO.ISessionInfo.KeysAndQueries') |
| [MasterGitCommit](SessionProxy_MasterGitCommit.md 'BoSSS.Foundation.IO.SessionProxy.MasterGitCommit') | See [MasterGitCommit](SessionInfo_MasterGitCommit.md 'BoSSS.Foundation.IO.SessionInfo.MasterGitCommit') |
| [Name](SessionProxy_Name.md 'BoSSS.Foundation.IO.SessionProxy.Name') | See [Name](SessionInfo_Name.md 'BoSSS.Foundation.IO.SessionInfo.Name') |
| [ProjectName](SessionProxy_ProjectName.md 'BoSSS.Foundation.IO.SessionProxy.ProjectName') | See [ProjectName](SessionInfo_ProjectName.md 'BoSSS.Foundation.IO.SessionInfo.ProjectName') |
| [RealSessionInfo](SessionProxy_RealSessionInfo.md 'BoSSS.Foundation.IO.SessionProxy.RealSessionInfo') | The real session reflected by this object<br/> |
| [RestartedFrom](SessionProxy_RestartedFrom.md 'BoSSS.Foundation.IO.SessionProxy.RestartedFrom') | See [RestartedFrom](SessionInfo_RestartedFrom.md 'BoSSS.Foundation.IO.SessionInfo.RestartedFrom') |
| [SuccessfulTermination](SessionProxy_SuccessfulTermination.md 'BoSSS.Foundation.IO.SessionProxy.SuccessfulTermination') | see [SuccessfulTermination](ISessionInfo_SuccessfulTermination.md 'BoSSS.Foundation.IO.ISessionInfo.SuccessfulTermination') |
| [Tags](SessionProxy_Tags.md 'BoSSS.Foundation.IO.SessionProxy.Tags') | See [Tags](SessionInfo_Tags.md 'BoSSS.Foundation.IO.SessionInfo.Tags') |
| [Timesteps](SessionProxy_Timesteps.md 'BoSSS.Foundation.IO.SessionProxy.Timesteps') | See [Timesteps](SessionInfo_Timesteps.md 'BoSSS.Foundation.IO.SessionInfo.Timesteps') |
| [WriteTime](SessionProxy_WriteTime.md 'BoSSS.Foundation.IO.SessionProxy.WriteTime') | See [WriteTime](SessionInfo_WriteTime.md 'BoSSS.Foundation.IO.SessionInfo.WriteTime'). Note that reading this<br/>property does  induce deserialization of the reflected<br/>session.<br/> |

| Methods | |
| :--- | :--- |
| [CopyFor(IDatabaseInfo)](SessionProxy_CopyFor_4f3FfRsypNKZFYpjE57FTQ.md 'BoSSS.Foundation.IO.SessionProxy.CopyFor(BoSSS.Foundation.IO.IDatabaseInfo)') | Creates a new session  for the given<br/>[targetDatabase](SessionProxy_CopyFor_4f3FfRsypNKZFYpjE57FTQ.md#BoSSS_Foundation_IO_SessionProxy_CopyFor(BoSSS_Foundation_IO_IDatabaseInfo)_targetDatabase 'BoSSS.Foundation.IO.SessionProxy.CopyFor(BoSSS.Foundation.IO.IDatabaseInfo).targetDatabase').<br/> |
| [Dispose()](SessionProxy_Dispose().md 'BoSSS.Foundation.IO.SessionProxy.Dispose()') | Dissing.<br/> |
| [Equals(ISessionInfo)](SessionProxy_Equals_YatAElypdx0rJf75n7ZQbQ.md 'BoSSS.Foundation.IO.SessionProxy.Equals(BoSSS.Foundation.IO.ISessionInfo)') | See [Equals(ISessionInfo)](SessionInfo_Equals_iwlUGxAvK5r+Ze07awHS7A.md 'BoSSS.Foundation.IO.SessionInfo.Equals(BoSSS.Foundation.IO.ISessionInfo)') |
| [GetGrids()](SessionProxy_GetGrids().md 'BoSSS.Foundation.IO.SessionProxy.GetGrids()') | See [GetGrids()](SessionInfo_GetGrids().md 'BoSSS.Foundation.IO.SessionInfo.GetGrids()') |
| [ToString()](SessionProxy_ToString().md 'BoSSS.Foundation.IO.SessionProxy.ToString()') | See [ToString()](SessionInfo_ToString().md 'BoSSS.Foundation.IO.SessionInfo.ToString()') |
