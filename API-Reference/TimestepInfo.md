#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.IO](BoSSS_Foundation_IO.md 'BoSSS.Foundation.IO')
## TimestepInfo Class
Information about a single time-step  
```csharp
public class TimestepInfo :
BoSSS.Foundation.IO.ITimestepInfo,
BoSSS.Foundation.IO.IDatabaseEntityInfo<BoSSS.Foundation.IO.ITimestepInfo>
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; TimestepInfo  

Implements [ITimestepInfo](ITimestepInfo.md 'BoSSS.Foundation.IO.ITimestepInfo'), [BoSSS.Foundation.IO.IDatabaseEntityInfo&lt;](IDatabaseEntityInfo_T_.md 'BoSSS.Foundation.IO.IDatabaseEntityInfo&lt;T&gt;')[ITimestepInfo](ITimestepInfo.md 'BoSSS.Foundation.IO.ITimestepInfo')[&gt;](IDatabaseEntityInfo_T_.md 'BoSSS.Foundation.IO.IDatabaseEntityInfo&lt;T&gt;')  

| Constructors | |
| :--- | :--- |
| [TimestepInfo()](TimestepInfo_TimestepInfo().md 'BoSSS.Foundation.IO.TimestepInfo.TimestepInfo()') | empty constructor for serialization<br/> |
| [TimestepInfo(double, ISessionInfo, TimestepNumber, IEnumerable&lt;DGField&gt;)](TimestepInfo__ctor_rAg5hHACQkFd4oSQrh5UGA.md 'BoSSS.Foundation.IO.TimestepInfo.TimestepInfo(double, BoSSS.Foundation.IO.ISessionInfo, BoSSS.Foundation.IO.TimestepNumber, System.Collections.Generic.IEnumerable&lt;BoSSS.Foundation.DGField&gt;)') | Constructs information about a time-step with given<br/>[fields](TimestepInfo__ctor_rAg5hHACQkFd4oSQrh5UGA.md#BoSSS_Foundation_IO_TimestepInfo_TimestepInfo(double_BoSSS_Foundation_IO_ISessionInfo_BoSSS_Foundation_IO_TimestepNumber_System_Collections_Generic_IEnumerable_BoSSS_Foundation_DGField_)_fields 'BoSSS.Foundation.IO.TimestepInfo.TimestepInfo(double, BoSSS.Foundation.IO.ISessionInfo, BoSSS.Foundation.IO.TimestepNumber, System.Collections.Generic.IEnumerable&lt;BoSSS.Foundation.DGField&gt;).fields').<br/> |
| [TimestepInfo(Guid, IDatabaseInfo)](TimestepInfo__ctor_xCGjPWnb1ExxPJJhLLKeAg.md 'BoSSS.Foundation.IO.TimestepInfo.TimestepInfo(System.Guid, BoSSS.Foundation.IO.IDatabaseInfo)') | Creates a new instance of [TimestepInfo](TimestepInfo.md 'BoSSS.Foundation.IO.TimestepInfo') |

| Properties | |
| :--- | :--- |
| [CreationTime](TimestepInfo_CreationTime.md 'BoSSS.Foundation.IO.TimestepInfo.CreationTime') | The time when the represented entity has been created.<br/> |
| [Database](TimestepInfo_Database.md 'BoSSS.Foundation.IO.TimestepInfo.Database') | The database where this info object is located<br/> |
| [FieldInitializers](TimestepInfo_FieldInitializers.md 'BoSSS.Foundation.IO.TimestepInfo.FieldInitializers') | Initializer of the fields associated with this time-step<br/> |
| [Fields](TimestepInfo_Fields.md 'BoSSS.Foundation.IO.TimestepInfo.Fields') | Contains information on the fields of this time-step.<br/> |
| [Grid](TimestepInfo_Grid.md 'BoSSS.Foundation.IO.TimestepInfo.Grid') | The grid associated with this time-step<br/> |
| [GridID](TimestepInfo_GridID.md 'BoSSS.Foundation.IO.TimestepInfo.GridID') | ID of the grid associated with this time-step<br/> |
| [ID](TimestepInfo_ID.md 'BoSSS.Foundation.IO.TimestepInfo.ID') | Unique identifier of the TimestepInfo object.<br/>- empty after construction<br/>- set through [SaveTimestep(TimestepInfo)](DatabaseDriver_SaveTimestep_G4yMusfhP6Sbad60GyJe5w.md 'BoSSS.Foundation.IO.DatabaseDriver.SaveTimestep(BoSSS.Foundation.IO.TimestepInfo)') |
| [Name](TimestepInfo_Name.md 'BoSSS.Foundation.IO.TimestepInfo.Name') | The name of the entity.<br/> |
| [PhysicalTime](TimestepInfo_PhysicalTime.md 'BoSSS.Foundation.IO.TimestepInfo.PhysicalTime') | Physical time of the time-step<br/> |
| [Session](TimestepInfo_Session.md 'BoSSS.Foundation.IO.TimestepInfo.Session') | The associated session<br/> |
| [StorageID](TimestepInfo_StorageID.md 'BoSSS.Foundation.IO.TimestepInfo.StorageID') | Guid of the vector which contains all the data of the time-step<br/>- empty after construction<br/>- set through [SaveTimestep(TimestepInfo)](DatabaseDriver_SaveTimestep_G4yMusfhP6Sbad60GyJe5w.md 'BoSSS.Foundation.IO.DatabaseDriver.SaveTimestep(BoSSS.Foundation.IO.TimestepInfo)') |
| [TimeStepNumber](TimestepInfo_TimeStepNumber.md 'BoSSS.Foundation.IO.TimestepInfo.TimeStepNumber') | See [ITimestepInfo](ITimestepInfo.md 'BoSSS.Foundation.IO.ITimestepInfo') |
| [WriteTime](TimestepInfo_WriteTime.md 'BoSSS.Foundation.IO.TimestepInfo.WriteTime') | The time when this object has been written to disc.<br/> |

| Methods | |
| :--- | :--- |
| [CopyFor(IDatabaseInfo)](TimestepInfo_CopyFor_hT0lz_cnowhXZmNzxJuqqg.md 'BoSSS.Foundation.IO.TimestepInfo.CopyFor(BoSSS.Foundation.IO.IDatabaseInfo)') | Copies this ITimestepInfo object for storage in a different database.<br/> |
| [FlattenHierarchy(List&lt;DGField&gt;, IEnumerable&lt;DGField&gt;)](TimestepInfo_FlattenHierarchy_pTJK+h18NN2r+2LWxG_5pg.md 'BoSSS.Foundation.IO.TimestepInfo.FlattenHierarchy(System.Collections.Generic.List&lt;BoSSS.Foundation.DGField&gt;, System.Collections.Generic.IEnumerable&lt;BoSSS.Foundation.DGField&gt;)') | The 'flattening' of the hierarchy is required because XDG fields<br/>depend on Level Sets.<br/> |
| [GetFields()](TimestepInfo_GetFields().md 'BoSSS.Foundation.IO.TimestepInfo.GetFields()') | Populates the lazy list of fields.<br/> |
| [Initialize(StreamingContext)](TimestepInfo_Initialize_tigLyB2qHMnSmLRrdluZCA.md 'BoSSS.Foundation.IO.TimestepInfo.Initialize(System.Runtime.Serialization.StreamingContext)') | Initialization method that is used both by the constructors<br/>and by the serialization to initialize non-persistent fields.<br/> |
| [ToString()](TimestepInfo_ToString().md 'BoSSS.Foundation.IO.TimestepInfo.ToString()') | Reports time-step number and physical time<br/> |
