#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Grid.Aggregation](BoSSS_Foundation_Grid_Aggregation.md 'BoSSS.Foundation.Grid.Aggregation')
## AggregationGrid Class
A grid, which is composed through the aggregation of cells in a parent grid ([ParentGrid](AggregationGrid_ParentGrid.md 'BoSSS.Foundation.Grid.Aggregation.AggregationGrid.ParentGrid')).  
```csharp
public class AggregationGrid :
BoSSS.Foundation.IO.IGridInfo,
BoSSS.Foundation.IO.IDatabaseEntityInfo<BoSSS.Foundation.IO.IGridInfo>,
System.IEquatable<BoSSS.Foundation.IO.IGridInfo>,
System.ICloneable,
BoSSS.Foundation.Grid.IGrid
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; AggregationGrid  

Implements [IGridInfo](IGridInfo.md 'BoSSS.Foundation.IO.IGridInfo'), [BoSSS.Foundation.IO.IDatabaseEntityInfo&lt;](IDatabaseEntityInfo_T_.md 'BoSSS.Foundation.IO.IDatabaseEntityInfo&lt;T&gt;')[IGridInfo](IGridInfo.md 'BoSSS.Foundation.IO.IGridInfo')[&gt;](IDatabaseEntityInfo_T_.md 'BoSSS.Foundation.IO.IDatabaseEntityInfo&lt;T&gt;'), [System.IEquatable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.IEquatable-1 'System.IEquatable`1')[IGridInfo](IGridInfo.md 'BoSSS.Foundation.IO.IGridInfo')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.IEquatable-1 'System.IEquatable`1'), [System.ICloneable](https://docs.microsoft.com/en-us/dotnet/api/System.ICloneable 'System.ICloneable'), [IGrid](IGrid.md 'BoSSS.Foundation.Grid.IGrid')  

| Constructors | |
| :--- | :--- |
| [AggregationGrid(IGrid, int[][], long[])](AggregationGrid__ctor_l7SntEOMJ7ZOpaZbhYYDow.md 'BoSSS.Foundation.Grid.Aggregation.AggregationGrid.AggregationGrid(BoSSS.Foundation.Grid.IGrid, int[][], long[])') | Constructor.<br/> |

| Fields | |
| :--- | :--- |
| [m_GridGuid](AggregationGrid_m_GridGuid.md 'BoSSS.Foundation.Grid.Aggregation.AggregationGrid.m_GridGuid') | see [ID](AggregationGrid_ID.md 'BoSSS.Foundation.Grid.Aggregation.AggregationGrid.ID');<br/> |
| [m_StorageGuid](AggregationGrid_m_StorageGuid.md 'BoSSS.Foundation.Grid.Aggregation.AggregationGrid.m_StorageGuid') | see [AggCellStorageGuid](AggregationGrid_AggCellStorageGuid.md 'BoSSS.Foundation.Grid.Aggregation.AggregationGrid.AggCellStorageGuid').<br/> |

| Properties | |
| :--- | :--- |
| [AggCellStorageGuid](AggregationGrid_AggCellStorageGuid.md 'BoSSS.Foundation.Grid.Aggregation.AggregationGrid.AggCellStorageGuid') | returns the Guid of the vector in which<br/>[BoSSS.Foundation.Grid.Aggregation.AggregationGrid.AggCells](https://docs.microsoft.com/en-us/dotnet/api/BoSSS.Foundation.Grid.Aggregation.AggregationGrid.AggCells 'BoSSS.Foundation.Grid.Aggregation.AggregationGrid.AggCells') is stored in the database. (see [SaveGrid(IGrid, IDatabaseInfo)](DatabaseDriver_SaveGrid_uwCHb5MTWKaQy5hXb1_PoQ.md 'BoSSS.Foundation.IO.DatabaseDriver.SaveGrid(BoSSS.Foundation.Grid.IGrid, BoSSS.Foundation.IO.IDatabaseInfo)'));<br/> |
| [CellPartitioning](AggregationGrid_CellPartitioning.md 'BoSSS.Foundation.Grid.Aggregation.AggregationGrid.CellPartitioning') | Gets the partition of cells over the MPI processes;<br/> |
| [Database](AggregationGrid_Database.md 'BoSSS.Foundation.Grid.Aggregation.AggregationGrid.Database') | Database which de-serialized this grid; implementation of [Database](IDatabaseEntityInfo_T__Database.md 'BoSSS.Foundation.IO.IDatabaseEntityInfo&lt;T&gt;.Database') |
| [Description](AggregationGrid_Description.md 'BoSSS.Foundation.Grid.Aggregation.AggregationGrid.Description') | a string to store some user-information about the grid;<br/> |
| [GridData](AggregationGrid_GridData.md 'BoSSS.Foundation.Grid.Aggregation.AggregationGrid.GridData') | returns the grid metrics, of type [AggregationGridData](AggregationGridData.md 'BoSSS.Foundation.Grid.Aggregation.AggregationGridData') |
| [ID](AggregationGrid_ID.md 'BoSSS.Foundation.Grid.Aggregation.AggregationGrid.ID') | Guid/Identification of this grid object in the database [Database](AggregationGrid_Database.md 'BoSSS.Foundation.Grid.Aggregation.AggregationGrid.Database') |
| [iGridData](AggregationGrid_iGridData.md 'BoSSS.Foundation.Grid.Aggregation.AggregationGrid.iGridData') | returns the grid metrics, of type [AggregationGridData](AggregationGridData.md 'BoSSS.Foundation.Grid.Aggregation.AggregationGridData') |
| [MyRank](AggregationGrid_MyRank.md 'BoSSS.Foundation.Grid.Aggregation.AggregationGrid.MyRank') | MPI process rank (within world communicator)<br/> |
| [Name](AggregationGrid_Name.md 'BoSSS.Foundation.Grid.Aggregation.AggregationGrid.Name') | grid name: implementation of [Name](IDatabaseEntityInfo_T__Name.md 'BoSSS.Foundation.IO.IDatabaseEntityInfo&lt;T&gt;.Name') |
| [NumberOfCells](AggregationGrid_NumberOfCells.md 'BoSSS.Foundation.Grid.Aggregation.AggregationGrid.NumberOfCells') | number of cells in the grid: implementation of [NumberOfCells](IGridInfo_NumberOfCells.md 'BoSSS.Foundation.IO.IGridInfo.NumberOfCells') |
| [ParentGrid](AggregationGrid_ParentGrid.md 'BoSSS.Foundation.Grid.Aggregation.AggregationGrid.ParentGrid') | parent grid object<br/> |
| [ParentGridID](AggregationGrid_ParentGridID.md 'BoSSS.Foundation.Grid.Aggregation.AggregationGrid.ParentGridID') | Guid ([ID](IDatabaseEntityInfo_T__ID.md 'BoSSS.Foundation.IO.IDatabaseEntityInfo&lt;T&gt;.ID') of parent grid [ParentGrid](AggregationGrid_ParentGrid.md 'BoSSS.Foundation.Grid.Aggregation.AggregationGrid.ParentGrid') |
| [PeriodicTrafo](AggregationGrid_PeriodicTrafo.md 'BoSSS.Foundation.Grid.Aggregation.AggregationGrid.PeriodicTrafo') | list of transformations which describe how some edges should be<br/>transformed to other edges;<br/> |
| [RootGrid](AggregationGrid_RootGrid.md 'BoSSS.Foundation.Grid.Aggregation.AggregationGrid.RootGrid') | For a sequence of aggregation grids, returns the root.<br/> |
| [Size](AggregationGrid_Size.md 'BoSSS.Foundation.Grid.Aggregation.AggregationGrid.Size') | MPI world communicator size <br/> |
| [SpatialDimension](AggregationGrid_SpatialDimension.md 'BoSSS.Foundation.Grid.Aggregation.AggregationGrid.SpatialDimension') | Either 1 for 1D, 2 for 2D or 3 for 3D.<br/> |

| Methods | |
| :--- | :--- |
| [CurrentGlobalIdPermutation()](AggregationGrid_CurrentGlobalIdPermutation().md 'BoSSS.Foundation.Grid.Aggregation.AggregationGrid.CurrentGlobalIdPermutation()') | Returns the current GlobalID - permutation of this grid,<br/>i.e. a mapping from the global index to the global ID.<br/> |
| [Equals(IGridInfo)](AggregationGrid_Equals_h4l3ry593yvo_fB9FCVShw.md 'BoSSS.Foundation.Grid.Aggregation.AggregationGrid.Equals(BoSSS.Foundation.IO.IGridInfo)') | Equality.<br/> |
| [InvalidateGridData()](AggregationGrid_InvalidateGridData().md 'BoSSS.Foundation.Grid.Aggregation.AggregationGrid.InvalidateGridData()') | Releases the object cached in [iGridData](AggregationGrid_iGridData.md 'BoSSS.Foundation.Grid.Aggregation.AggregationGrid.iGridData'); this is necessary if <br/>the grid object was changed somehow.<br/> |
| [ToString()](AggregationGrid_ToString().md 'BoSSS.Foundation.Grid.Aggregation.AggregationGrid.ToString()') | Creates a human-readable string representation of the grid info object.<br/> |
