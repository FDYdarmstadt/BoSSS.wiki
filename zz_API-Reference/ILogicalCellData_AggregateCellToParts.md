#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Grid](BoSSS_Foundation_Grid.md 'BoSSS.Foundation.Grid').[ILogicalCellData](ILogicalCellData.md 'BoSSS.Foundation.Grid.ILogicalCellData')
## ILogicalCellData.AggregateCellToParts Property
Mapping from logical cells to geometrical cells; only required if geometrical and logical cells are not identical, *otherwise null*.  
- 1st index: local (logical) cell index  
- 2nd index: enumeration of geometrical cells (parts)  
```csharp
int[][] AggregateCellToParts { get; }
```
#### Property Value
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')
