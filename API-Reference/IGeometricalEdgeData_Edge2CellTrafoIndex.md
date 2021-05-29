#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Grid](BoSSS_Foundation_Grid.md 'BoSSS.Foundation.Grid').[IGeometricalEdgeData](IGeometricalEdgeData.md 'BoSSS.Foundation.Grid.IGeometricalEdgeData')
## IGeometricalEdgeData.Edge2CellTrafoIndex Property
Edge-to-Cell - transformation index, i.e. index into [Edge2CellTrafos](IGeometricalEdgeData_Edge2CellTrafos.md 'BoSSS.Foundation.Grid.IGeometricalEdgeData.Edge2CellTrafos');  
- 1st index: local edge index; resp. part index (for aggregate grids).  
- 2nd index: 0,1 first and second neighbor;  
```csharp
int[,] Edge2CellTrafoIndex { get; }
```
#### Property Value
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')
