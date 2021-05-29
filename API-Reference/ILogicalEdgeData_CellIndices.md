#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Grid](BoSSS_Foundation_Grid.md 'BoSSS.Foundation.Grid').[ILogicalEdgeData](ILogicalEdgeData.md 'BoSSS.Foundation.Grid.ILogicalEdgeData')
## ILogicalEdgeData.CellIndices Property
Local cell indices of cells that belong to an edge.  
- 1st index: local edge index  
- 2nd index: 0,1 first and second neighbor;  
```csharp
int[,] CellIndices { get; }
```
#### Property Value
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')
### Remarks
Example: Let be [CellIndices](ILogicalEdgeData_CellIndices.md 'BoSSS.Foundation.Grid.ILogicalEdgeData.CellIndices')[i,0] = 123 and  
[CellIndices](ILogicalEdgeData_CellIndices.md 'BoSSS.Foundation.Grid.ILogicalEdgeData.CellIndices')[i,1] = 321; Then edge i is located  
on the intersection of (the closure of) cell 123 and cell 321;  
A negative cell index indicates that an edge is only subset of  
one cell (cells on the border of an domain). The negative cell  
index is always stored at the 2nd entry.  
