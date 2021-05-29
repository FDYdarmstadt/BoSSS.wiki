#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.IO](BoSSS_Foundation_IO.md 'BoSSS.Foundation.IO')
## IDatabaseEntityInfo&lt;T&gt; Interface
Common interface for all entities that can be saved to a database.  
```csharp
public interface IDatabaseEntityInfo<out T>
    where T : BoSSS.Foundation.IO.IDatabaseEntityInfo<T>
```
#### Type parameters
<a name='BoSSS_Foundation_IO_IDatabaseEntityInfo_T__T'></a>
`T`  
The type of the database entity (required for type-safe copy  
operations)  
  

Derived  
&#8627; [AggregationGrid](AggregationGrid.md 'BoSSS.Foundation.Grid.Aggregation.AggregationGrid')  
&#8627; [GridCommons](GridCommons.md 'BoSSS.Foundation.Grid.Classic.GridCommons')  
&#8627; [IGrid](IGrid.md 'BoSSS.Foundation.Grid.IGrid')  
&#8627; [GridProxy](GridProxy.md 'BoSSS.Foundation.IO.GridProxy')  
&#8627; [IGridInfo](IGridInfo.md 'BoSSS.Foundation.IO.IGridInfo')  
&#8627; [ISessionInfo](ISessionInfo.md 'BoSSS.Foundation.IO.ISessionInfo')  
&#8627; [ITimestepInfo](ITimestepInfo.md 'BoSSS.Foundation.IO.ITimestepInfo')  
&#8627; [SessionInfo](SessionInfo.md 'BoSSS.Foundation.IO.SessionInfo')  
&#8627; [SessionProxy](SessionProxy.md 'BoSSS.Foundation.IO.SessionProxy')  
&#8627; [NullSessionInfo](SessionProxy_NullSessionInfo.md 'BoSSS.Foundation.IO.SessionProxy.NullSessionInfo')  
&#8627; [TimestepInfo](TimestepInfo.md 'BoSSS.Foundation.IO.TimestepInfo')  
&#8627; [TimestepProxy](TimestepProxy.md 'BoSSS.Foundation.IO.TimestepProxy')  

| Properties | |
| :--- | :--- |
| [CreationTime](IDatabaseEntityInfo_T__CreationTime.md 'BoSSS.Foundation.IO.IDatabaseEntityInfo&lt;T&gt;.CreationTime') | The time when the represented entity has been created.<br/> |
| [Database](IDatabaseEntityInfo_T__Database.md 'BoSSS.Foundation.IO.IDatabaseEntityInfo&lt;T&gt;.Database') | The database where this info object is located.<br/> |
| [ID](IDatabaseEntityInfo_T__ID.md 'BoSSS.Foundation.IO.IDatabaseEntityInfo&lt;T&gt;.ID') | Unique identifier of the specific IDatabaseEntityInfo object.<br/> |
| [Name](IDatabaseEntityInfo_T__Name.md 'BoSSS.Foundation.IO.IDatabaseEntityInfo&lt;T&gt;.Name') | The name of the entity.<br/> |
| [WriteTime](IDatabaseEntityInfo_T__WriteTime.md 'BoSSS.Foundation.IO.IDatabaseEntityInfo&lt;T&gt;.WriteTime') | The time when this object has been written to disc.<br/> |

| Methods | |
| :--- | :--- |
| [CopyFor(IDatabaseInfo)](IDatabaseEntityInfo_T__CopyFor_pI+Keheb3odFSHv1wv3aeA.md 'BoSSS.Foundation.IO.IDatabaseEntityInfo&lt;T&gt;.CopyFor(BoSSS.Foundation.IO.IDatabaseInfo)') | Copies this IDatabaseObjectInfo object for storage in a different<br/>database.<br/> |
