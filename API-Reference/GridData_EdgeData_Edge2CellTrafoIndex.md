#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Grid.Classic](BoSSS_Foundation_Grid_Classic.md 'BoSSS.Foundation.Grid.Classic').[GridData](GridData.md 'BoSSS.Foundation.Grid.Classic.GridData').[EdgeData](GridData_EdgeData.md 'BoSSS.Foundation.Grid.Classic.GridData.EdgeData')
## GridData.EdgeData.Edge2CellTrafoIndex Property
Edge-to-Cell - transformation index, i.e. index into [Edge2CellTrafos](GridData_EdgeData_Edge2CellTrafos.md 'BoSSS.Foundation.Grid.Classic.GridData.EdgeData.Edge2CellTrafos');  
- 1st index: local edge index;  
- 2nd index: 0,1 first and second neighbor;  
```csharp
public int[,] Edge2CellTrafoIndex { get; set; }
```
#### Property Value
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')

Implements [Edge2CellTrafoIndex](IGeometricalEdgeData_Edge2CellTrafoIndex.md 'BoSSS.Foundation.Grid.IGeometricalEdgeData.Edge2CellTrafoIndex')  
