#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Grid.Classic](BoSSS_Foundation_Grid_Classic.md 'BoSSS.Foundation.Grid.Classic').[GridCorrelation](GridCorrelation.md 'BoSSS.Foundation.Grid.Classic.GridCorrelation')
## GridCorrelation.TargetIdx Field
Mapping from local cell indices of the old grid to global cell indices of the new grid.  
- 1st index: local cell index into old grid  
- 2nd index: enumeration; for cells which are refined, this maps to the subdivisions; for coarsened cells, or cells which are not changed, the enumeration contains only one element.  
- content: global target index (index into new grid) of respective cell.  
```csharp
private int[][] TargetIdx;
```
#### Field Value
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')
