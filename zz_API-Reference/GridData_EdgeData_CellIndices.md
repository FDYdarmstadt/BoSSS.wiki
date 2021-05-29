#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Grid.Classic](BoSSS_Foundation_Grid_Classic.md 'BoSSS.Foundation.Grid.Classic').[GridData](GridData.md 'BoSSS.Foundation.Grid.Classic.GridData').[EdgeData](GridData_EdgeData.md 'BoSSS.Foundation.Grid.Classic.GridData.EdgeData')
## GridData.EdgeData.CellIndices Property
local cell indices of cells that belong to an edge;  
- 1st index: local edge index  
- 2nd index: 0,1 first and second neighbor;  
```csharp
public int[,] CellIndices { get; set; }
```
#### Property Value
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')

Implements [CellIndices](ILogicalEdgeData_CellIndices.md 'BoSSS.Foundation.Grid.ILogicalEdgeData.CellIndices'), [CellIndices](IGeometricalEdgeData_CellIndices.md 'BoSSS.Foundation.Grid.IGeometricalEdgeData.CellIndices')  
### Remarks
Example: Let be [CellIndices](GridData_EdgeData_CellIndices.md 'BoSSS.Foundation.Grid.Classic.GridData.EdgeData.CellIndices')[i,0] = 123 and  
[CellIndices](GridData_EdgeData_CellIndices.md 'BoSSS.Foundation.Grid.Classic.GridData.EdgeData.CellIndices')[i,1] = 321; Then edge i is located  
on the intersection of (the closure of) cell 123 and cell 321;  
A negative cell index indicates that an edge is only subset of  
one cell (cells on the border of an domain). The negative cell  
index is always stored at the 2nd entry.  
