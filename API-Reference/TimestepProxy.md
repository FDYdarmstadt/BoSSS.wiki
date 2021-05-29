#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.IO](BoSSS_Foundation_IO.md 'BoSSS.Foundation.IO')
## TimestepProxy Class
A proxy for [TimestepInfo](TimestepInfo.md 'BoSSS.Foundation.IO.TimestepInfo') objects that allows for lazy  
loading  
```csharp
public class TimestepProxy :
BoSSS.Foundation.IO.ITimestepInfo,
BoSSS.Foundation.IO.IDatabaseEntityInfo<BoSSS.Foundation.IO.ITimestepInfo>
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; TimestepProxy  

Implements [ITimestepInfo](ITimestepInfo.md 'BoSSS.Foundation.IO.ITimestepInfo'), [BoSSS.Foundation.IO.IDatabaseEntityInfo&lt;](IDatabaseEntityInfo_T_.md 'BoSSS.Foundation.IO.IDatabaseEntityInfo&lt;T&gt;')[ITimestepInfo](ITimestepInfo.md 'BoSSS.Foundation.IO.ITimestepInfo')[&gt;](IDatabaseEntityInfo_T_.md 'BoSSS.Foundation.IO.IDatabaseEntityInfo&lt;T&gt;')  

| Constructors | |
| :--- | :--- |
| [TimestepProxy(Guid, ISessionInfo)](TimestepProxy__ctor_yMZnLMddtzVAer3YJ8n6jg.md 'BoSSS.Foundation.IO.TimestepProxy.TimestepProxy(System.Guid, BoSSS.Foundation.IO.ISessionInfo)') | Constructs a proxy for the time-step with the given<br/>[timestepGuid](TimestepProxy__ctor_yMZnLMddtzVAer3YJ8n6jg.md#BoSSS_Foundation_IO_TimestepProxy_TimestepProxy(System_Guid_BoSSS_Foundation_IO_ISessionInfo)_timestepGuid 'BoSSS.Foundation.IO.TimestepProxy.TimestepProxy(System.Guid, BoSSS.Foundation.IO.ISessionInfo).timestepGuid') within the given<br/>[session](TimestepProxy__ctor_yMZnLMddtzVAer3YJ8n6jg.md#BoSSS_Foundation_IO_TimestepProxy_TimestepProxy(System_Guid_BoSSS_Foundation_IO_ISessionInfo)_session 'BoSSS.Foundation.IO.TimestepProxy.TimestepProxy(System.Guid, BoSSS.Foundation.IO.ISessionInfo).session').<br/> |

| Fields | |
| :--- | :--- |
| [realTimestepInfo](TimestepProxy_realTimestepInfo.md 'BoSSS.Foundation.IO.TimestepProxy.realTimestepInfo') | The real time-step reflected by this object<br/> |

| Properties | |
| :--- | :--- |
| [CreationTime](TimestepProxy_CreationTime.md 'BoSSS.Foundation.IO.TimestepProxy.CreationTime') | See [CreationTime](TimestepInfo_CreationTime.md 'BoSSS.Foundation.IO.TimestepInfo.CreationTime') |
| [Database](TimestepProxy_Database.md 'BoSSS.Foundation.IO.TimestepProxy.Database') | The associated database<br/> |
| [FieldInitializers](TimestepProxy_FieldInitializers.md 'BoSSS.Foundation.IO.TimestepProxy.FieldInitializers') | See [FieldInitializers](TimestepInfo_FieldInitializers.md 'BoSSS.Foundation.IO.TimestepInfo.FieldInitializers') |
| [Fields](TimestepProxy_Fields.md 'BoSSS.Foundation.IO.TimestepProxy.Fields') | See [Fields](TimestepInfo_Fields.md 'BoSSS.Foundation.IO.TimestepInfo.Fields') |
| [Grid](TimestepProxy_Grid.md 'BoSSS.Foundation.IO.TimestepProxy.Grid') | See [Grid](TimestepInfo_Grid.md 'BoSSS.Foundation.IO.TimestepInfo.Grid') |
| [GridID](TimestepProxy_GridID.md 'BoSSS.Foundation.IO.TimestepProxy.GridID') | See [GridID](TimestepInfo_GridID.md 'BoSSS.Foundation.IO.TimestepInfo.GridID') |
| [ID](TimestepProxy_ID.md 'BoSSS.Foundation.IO.TimestepProxy.ID') | The unique ID of the time-step<br/> |
| [Name](TimestepProxy_Name.md 'BoSSS.Foundation.IO.TimestepProxy.Name') | See [Name](TimestepInfo_Name.md 'BoSSS.Foundation.IO.TimestepInfo.Name') |
| [PhysicalTime](TimestepProxy_PhysicalTime.md 'BoSSS.Foundation.IO.TimestepProxy.PhysicalTime') | See [PhysicalTime](TimestepInfo_PhysicalTime.md 'BoSSS.Foundation.IO.TimestepInfo.PhysicalTime') |
| [Session](TimestepProxy_Session.md 'BoSSS.Foundation.IO.TimestepProxy.Session') | The associated session<br/> |
| [StorageID](TimestepProxy_StorageID.md 'BoSSS.Foundation.IO.TimestepProxy.StorageID') | See [StorageID](TimestepInfo_StorageID.md 'BoSSS.Foundation.IO.TimestepInfo.StorageID') |
| [TimeStepNumber](TimestepProxy_TimeStepNumber.md 'BoSSS.Foundation.IO.TimestepProxy.TimeStepNumber') | See [TimeStepNumber](TimestepInfo_TimeStepNumber.md 'BoSSS.Foundation.IO.TimestepInfo.TimeStepNumber') |
| [WriteTime](TimestepProxy_WriteTime.md 'BoSSS.Foundation.IO.TimestepProxy.WriteTime') | See [WriteTime](TimestepInfo_WriteTime.md 'BoSSS.Foundation.IO.TimestepInfo.WriteTime') |

| Methods | |
| :--- | :--- |
| [CopyFor(IDatabaseInfo)](TimestepProxy_CopyFor_eaQN_V7lSaVzCUyplq3KCw.md 'BoSSS.Foundation.IO.TimestepProxy.CopyFor(BoSSS.Foundation.IO.IDatabaseInfo)') | See [CopyFor(IDatabaseInfo)](TimestepInfo_CopyFor_hT0lz_cnowhXZmNzxJuqqg.md 'BoSSS.Foundation.IO.TimestepInfo.CopyFor(BoSSS.Foundation.IO.IDatabaseInfo)') |
| [GetInternal()](TimestepProxy_GetInternal().md 'BoSSS.Foundation.IO.TimestepProxy.GetInternal()') | Returns the object behind the proxy<br/> |
| [ToString()](TimestepProxy_ToString().md 'BoSSS.Foundation.IO.TimestepProxy.ToString()') | See [ToString()](TimestepInfo_ToString().md 'BoSSS.Foundation.IO.TimestepInfo.ToString()') |
