#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Grid](BoSSS_Foundation_Grid.md 'BoSSS.Foundation.Grid').[IGeometricalEdgeData](IGeometricalEdgeData.md 'BoSSS.Foundation.Grid.IGeometricalEdgeData')
## IGeometricalEdgeData.LogicalCellIndices Property
Local *logical* cell indices of cells that belong to an edge.  
- 1st index: local edge index  
- 2nd index: 0,1 first and second neighbor;  
```csharp
int[,] LogicalCellIndices { get; }
```
#### Property Value
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')
