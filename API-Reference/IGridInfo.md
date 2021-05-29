#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.IO](BoSSS_Foundation_IO.md 'BoSSS.Foundation.IO')
## IGridInfo Interface
Provides basic information about a grid.  
This interface serves as a kind of filter, providing only the information  
that is necessary for database-related operations.  
```csharp
public interface IGridInfo :
BoSSS.Foundation.IO.IDatabaseEntityInfo<BoSSS.Foundation.IO.IGridInfo>,
System.IEquatable<BoSSS.Foundation.IO.IGridInfo>
```

Derived  
&#8627; [AggregationGrid](AggregationGrid.md 'BoSSS.Foundation.Grid.Aggregation.AggregationGrid')  
&#8627; [GridCommons](GridCommons.md 'BoSSS.Foundation.Grid.Classic.GridCommons')  
&#8627; [IGrid](IGrid.md 'BoSSS.Foundation.Grid.IGrid')  
&#8627; [GridProxy](GridProxy.md 'BoSSS.Foundation.IO.GridProxy')  

Implements [BoSSS.Foundation.IO.IDatabaseEntityInfo&lt;](IDatabaseEntityInfo_T_.md 'BoSSS.Foundation.IO.IDatabaseEntityInfo&lt;T&gt;')[IGridInfo](IGridInfo.md 'BoSSS.Foundation.IO.IGridInfo')[&gt;](IDatabaseEntityInfo_T_.md 'BoSSS.Foundation.IO.IDatabaseEntityInfo&lt;T&gt;'), [System.IEquatable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.IEquatable-1 'System.IEquatable`1')[IGridInfo](IGridInfo.md 'BoSSS.Foundation.IO.IGridInfo')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.IEquatable-1 'System.IEquatable`1')  

| Properties | |
| :--- | :--- |
| [AllDataVectorIDs](IGridInfo_AllDataVectorIDs.md 'BoSSS.Foundation.IO.IGridInfo.AllDataVectorIDs') | collection of all (parallel) data vectors used in the grid<br/> |
| [Description](IGridInfo_Description.md 'BoSSS.Foundation.IO.IGridInfo.Description') | a string to store some user-information about the grid;<br/> |
| [EdgeTagNames](IGridInfo_EdgeTagNames.md 'BoSSS.Foundation.IO.IGridInfo.EdgeTagNames') | This is a mapping from each used  to a string that<br/>provides a name and additional information about the EdgeTag. The<br/>intention for this member is to provide both, a name (e.g.<br/>'Left wall') for different regions of the boundary as well as<br/>boundary condition type info (e.g. 'inlet' or 'wall' or 'outflow' ...).<br/> |
| [NumberOfCells](IGridInfo_NumberOfCells.md 'BoSSS.Foundation.IO.IGridInfo.NumberOfCells') | The number of grid cells.<br/> |
| [SpatialDimension](IGridInfo_SpatialDimension.md 'BoSSS.Foundation.IO.IGridInfo.SpatialDimension') | The simplex dimension in the sense of measure-theory.<br/> |
