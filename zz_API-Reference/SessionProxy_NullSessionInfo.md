#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.IO](BoSSS_Foundation_IO.md 'BoSSS.Foundation.IO').[SessionProxy](SessionProxy.md 'BoSSS.Foundation.IO.SessionProxy')
## SessionProxy.NullSessionInfo Class
Null object that is used whenever loading a session fails.  
```csharp
public class SessionProxy.NullSessionInfo :
BoSSS.Foundation.IO.ISessionInfo,
BoSSS.Foundation.IO.IDatabaseEntityInfo<BoSSS.Foundation.IO.ISessionInfo>,
System.IEquatable<BoSSS.Foundation.IO.ISessionInfo>,
System.IDisposable
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; NullSessionInfo  

Implements [ISessionInfo](ISessionInfo.md 'BoSSS.Foundation.IO.ISessionInfo'), [BoSSS.Foundation.IO.IDatabaseEntityInfo&lt;](IDatabaseEntityInfo_T_.md 'BoSSS.Foundation.IO.IDatabaseEntityInfo&lt;T&gt;')[ISessionInfo](ISessionInfo.md 'BoSSS.Foundation.IO.ISessionInfo')[&gt;](IDatabaseEntityInfo_T_.md 'BoSSS.Foundation.IO.IDatabaseEntityInfo&lt;T&gt;'), [System.IEquatable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.IEquatable-1 'System.IEquatable`1')[ISessionInfo](ISessionInfo.md 'BoSSS.Foundation.IO.ISessionInfo')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.IEquatable-1 'System.IEquatable`1'), [System.IDisposable](https://docs.microsoft.com/en-us/dotnet/api/System.IDisposable 'System.IDisposable')  

| Constructors | |
| :--- | :--- |
| [NullSessionInfo()](SessionProxy_NullSessionInfo_NullSessionInfo().md 'BoSSS.Foundation.IO.SessionProxy.NullSessionInfo.NullSessionInfo()') | Forbid creation<br/> |

| Fields | |
| :--- | :--- |
| [Instance](SessionProxy_NullSessionInfo_Instance.md 'BoSSS.Foundation.IO.SessionProxy.NullSessionInfo.Instance') | The one and only instance of this class.<br/> |

| Properties | |
| :--- | :--- |
| [ComputeNodeNames](SessionProxy_NullSessionInfo_ComputeNodeNames.md 'BoSSS.Foundation.IO.SessionProxy.NullSessionInfo.ComputeNodeNames') | An empty list<br/> |
| [CreationTime](SessionProxy_NullSessionInfo_CreationTime.md 'BoSSS.Foundation.IO.SessionProxy.NullSessionInfo.CreationTime') | See [System.DateTime.MinValue](https://docs.microsoft.com/en-us/dotnet/api/System.DateTime.MinValue 'System.DateTime.MinValue') |
| [Database](SessionProxy_NullSessionInfo_Database.md 'BoSSS.Foundation.IO.SessionProxy.NullSessionInfo.Database') | See [Instance](NullDatabaseInfo_Instance.md 'BoSSS.Foundation.IO.NullDatabaseInfo.Instance') |
| [DeployPath](SessionProxy_NullSessionInfo_DeployPath.md 'BoSSS.Foundation.IO.SessionProxy.NullSessionInfo.DeployPath') |  |
| [Description](SessionProxy_NullSessionInfo_Description.md 'BoSSS.Foundation.IO.SessionProxy.NullSessionInfo.Description') | Always empty; writing is a non-operation<br/> |
| [ID](SessionProxy_NullSessionInfo_ID.md 'BoSSS.Foundation.IO.SessionProxy.NullSessionInfo.ID') | An empty guid<br/> |
| [KeysAndQueries](SessionProxy_NullSessionInfo_KeysAndQueries.md 'BoSSS.Foundation.IO.SessionProxy.NullSessionInfo.KeysAndQueries') | Nix<br/> |
| [MasterGitCommit](SessionProxy_NullSessionInfo_MasterGitCommit.md 'BoSSS.Foundation.IO.SessionProxy.NullSessionInfo.MasterGitCommit') | An empty string<br/> |
| [Name](SessionProxy_NullSessionInfo_Name.md 'BoSSS.Foundation.IO.SessionProxy.NullSessionInfo.Name') | An empty string; writing is a non-operation<br/> |
| [ProjectName](SessionProxy_NullSessionInfo_ProjectName.md 'BoSSS.Foundation.IO.SessionProxy.NullSessionInfo.ProjectName') | Always empty; writing is a non-operation<br/> |
| [RestartedFrom](SessionProxy_NullSessionInfo_RestartedFrom.md 'BoSSS.Foundation.IO.SessionProxy.NullSessionInfo.RestartedFrom') | An empty guid<br/> |
| [SuccessfulTermination](SessionProxy_NullSessionInfo_SuccessfulTermination.md 'BoSSS.Foundation.IO.SessionProxy.NullSessionInfo.SuccessfulTermination') | always false<br/> |
| [Tags](SessionProxy_NullSessionInfo_Tags.md 'BoSSS.Foundation.IO.SessionProxy.NullSessionInfo.Tags') |  |
| [Timesteps](SessionProxy_NullSessionInfo_Timesteps.md 'BoSSS.Foundation.IO.SessionProxy.NullSessionInfo.Timesteps') | An empty list<br/> |
| [WriteTime](SessionProxy_NullSessionInfo_WriteTime.md 'BoSSS.Foundation.IO.SessionProxy.NullSessionInfo.WriteTime') | See [System.DateTime.MinValue](https://docs.microsoft.com/en-us/dotnet/api/System.DateTime.MinValue 'System.DateTime.MinValue') |

| Methods | |
| :--- | :--- |
| [CopyFor(IDatabaseInfo)](SessionProxy_NullSessionInfo_CopyFor_Qsr999VaI6o66Y8ynJhwNg.md 'BoSSS.Foundation.IO.SessionProxy.NullSessionInfo.CopyFor(BoSSS.Foundation.IO.IDatabaseInfo)') | Always throws [System.NotImplementedException](https://docs.microsoft.com/en-us/dotnet/api/System.NotImplementedException 'System.NotImplementedException') |
| [Dispose()](SessionProxy_NullSessionInfo_Dispose().md 'BoSSS.Foundation.IO.SessionProxy.NullSessionInfo.Dispose()') | Does nothing.<br/> |
| [Equals(ISessionInfo)](SessionProxy_NullSessionInfo_Equals_XL04JgS8ndqLYW2E4_z+_w.md 'BoSSS.Foundation.IO.SessionProxy.NullSessionInfo.Equals(BoSSS.Foundation.IO.ISessionInfo)') | See [System.Object.ReferenceEquals(System.Object,System.Object)](https://docs.microsoft.com/en-us/dotnet/api/System.Object.ReferenceEquals#System_Object_ReferenceEquals_System_Object,System_Object_ 'System.Object.ReferenceEquals(System.Object,System.Object)') |
| [GetGrids()](SessionProxy_NullSessionInfo_GetGrids().md 'BoSSS.Foundation.IO.SessionProxy.NullSessionInfo.GetGrids()') | An empty list<br/> |
| [ToString()](SessionProxy_NullSessionInfo_ToString().md 'BoSSS.Foundation.IO.SessionProxy.NullSessionInfo.ToString()') | Displays an error message<br/> |
