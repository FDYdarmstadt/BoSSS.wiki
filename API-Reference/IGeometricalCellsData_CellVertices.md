#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Grid](BoSSS_Foundation_Grid.md 'BoSSS.Foundation.Grid').[IGeometricalCellsData](IGeometricalCellsData.md 'BoSSS.Foundation.Grid.IGeometricalCellsData')
## IGeometricalCellsData.CellVertices Property
Mapping from cells to vertices/nodes of the grid (stored in  
[Coordinates](IVertexData_Coordinates.md 'BoSSS.Foundation.Grid.IVertexData.Coordinates'))   
- content: indices into [Coordinates](IVertexData_Coordinates.md 'BoSSS.Foundation.Grid.IVertexData.Coordinates')   
- 1st index: local cell index (externals included)   
- 2nd index: cell vertex index  
```csharp
int[][] CellVertices { get; }
```
#### Property Value
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')
