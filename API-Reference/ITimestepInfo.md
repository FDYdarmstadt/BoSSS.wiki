#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.IO](BoSSS_Foundation_IO.md 'BoSSS.Foundation.IO')
## ITimestepInfo Interface
Information about a single time-step  
```csharp
public interface ITimestepInfo :
BoSSS.Foundation.IO.IDatabaseEntityInfo<BoSSS.Foundation.IO.ITimestepInfo>
```

Derived  
&#8627; [TimestepInfo](TimestepInfo.md 'BoSSS.Foundation.IO.TimestepInfo')  
&#8627; [TimestepProxy](TimestepProxy.md 'BoSSS.Foundation.IO.TimestepProxy')  

Implements [BoSSS.Foundation.IO.IDatabaseEntityInfo&lt;](IDatabaseEntityInfo_T_.md 'BoSSS.Foundation.IO.IDatabaseEntityInfo&lt;T&gt;')[ITimestepInfo](ITimestepInfo.md 'BoSSS.Foundation.IO.ITimestepInfo')[&gt;](IDatabaseEntityInfo_T_.md 'BoSSS.Foundation.IO.IDatabaseEntityInfo&lt;T&gt;')  

| Properties | |
| :--- | :--- |
| [FieldInitializers](ITimestepInfo_FieldInitializers.md 'BoSSS.Foundation.IO.ITimestepInfo.FieldInitializers') | Information about the DG fields in this time-step: DG basis, class<br/>type, identification, ...<br/> |
| [Fields](ITimestepInfo_Fields.md 'BoSSS.Foundation.IO.ITimestepInfo.Fields') | Contains information on the fields of this time-step.<br/> |
| [Grid](ITimestepInfo_Grid.md 'BoSSS.Foundation.IO.ITimestepInfo.Grid') | The grid corresponding to this time-step.<br/> |
| [GridID](ITimestepInfo_GridID.md 'BoSSS.Foundation.IO.ITimestepInfo.GridID') | Stores information which grid is assigned to this time-step without<br/>having to load the grid.<br/> |
| [PhysicalTime](ITimestepInfo_PhysicalTime.md 'BoSSS.Foundation.IO.ITimestepInfo.PhysicalTime') | Physical time in the simulation<br/> |
| [Session](ITimestepInfo_Session.md 'BoSSS.Foundation.IO.ITimestepInfo.Session') | The session this time-step belongs to.<br/> |
| [StorageID](ITimestepInfo_StorageID.md 'BoSSS.Foundation.IO.ITimestepInfo.StorageID') | Unique identifier referring to the storage vector<br/> |
| [TimeStepNumber](ITimestepInfo_TimeStepNumber.md 'BoSSS.Foundation.IO.ITimestepInfo.TimeStepNumber') | The time-step index/number is represented by the first entry in the<br/>array. In order to handle inner iterations (and possibly inner<br/>iterations of inner iterations, and so on), the subsequent array<br/>elements can be used. E.g. time-step 12 with solver iteration 2323<br/>and sub-iteration 369 would be Indices == [12, 2323, 369].<br/> |
