#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Grid.Classic](BoSSS_Foundation_Grid_Classic.md 'BoSSS.Foundation.Grid.Classic').[GridData](GridData.md 'BoSSS.Foundation.Grid.Classic.GridData').[CellData](GridData_CellData.md 'BoSSS.Foundation.Grid.Classic.GridData.CellData')
## GridData.CellData.CellVertices Property
Mapping from cells to vertices/nodes of the grid (stored in  
[Coordinates](IVertexData_Coordinates.md 'BoSSS.Foundation.Grid.IVertexData.Coordinates'))   
- content: indices into [Coordinates](IVertexData_Coordinates.md 'BoSSS.Foundation.Grid.IVertexData.Coordinates')   
- 1st index: local cell index (externals included)   
- 2nd index: cell vertex index  
```csharp
public int[][] CellVertices { get; set; }
```
#### Property Value
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')

Implements [CellVertices](IGeometricalCellsData_CellVertices.md 'BoSSS.Foundation.Grid.IGeometricalCellsData.CellVertices')  
