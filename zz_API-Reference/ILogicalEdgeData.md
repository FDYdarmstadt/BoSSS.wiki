#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Grid](BoSSS_Foundation_Grid.md 'BoSSS.Foundation.Grid')
## ILogicalEdgeData Interface
```csharp
public interface ILogicalEdgeData
```

Derived  
&#8627; [EdgeData](GridData_EdgeData.md 'BoSSS.Foundation.Grid.Classic.GridData.EdgeData')  

| Properties | |
| :--- | :--- |
| [CellIndices](ILogicalEdgeData_CellIndices.md 'BoSSS.Foundation.Grid.ILogicalEdgeData.CellIndices') | Local cell indices of cells that belong to an edge.<br/>- 1st index: local edge index<br/>- 2nd index: 0,1 first and second neighbor;<br/> |
| [Count](ILogicalEdgeData_Count.md 'BoSSS.Foundation.Grid.ILogicalEdgeData.Count') | total number of all edges handled on this processor;<br/> |
| [EdgeToParts](ILogicalEdgeData_EdgeToParts.md 'BoSSS.Foundation.Grid.ILogicalEdgeData.EdgeToParts') | Only used for aggregation grids, where each edge can be triangulated.<br/>- 1st index: local edge index<br/>- 2nd index: enumeration of parts.<br/> |

| Methods | |
| :--- | :--- |
| [GetEdgeArea(int)](ILogicalEdgeData_GetEdgeArea_YpW7YhovVjKjDdk5MA+RTQ.md 'BoSSS.Foundation.Grid.ILogicalEdgeData.GetEdgeArea(int)') | returns the area (to be more exact: the (D-1) - dimensional measure) of the logical edge [e](ILogicalEdgeData_GetEdgeArea_YpW7YhovVjKjDdk5MA+RTQ.md#BoSSS_Foundation_Grid_ILogicalEdgeData_GetEdgeArea(int)_e 'BoSSS.Foundation.Grid.ILogicalEdgeData.GetEdgeArea(int).e'),<br/>which is the sum of all geometrical parts<br/> |
