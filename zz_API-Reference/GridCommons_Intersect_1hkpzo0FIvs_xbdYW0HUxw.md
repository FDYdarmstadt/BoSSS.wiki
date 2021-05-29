#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Grid.Classic](BoSSS_Foundation_Grid_Classic.md 'BoSSS.Foundation.Grid.Classic').[GridCommons](GridCommons.md 'BoSSS.Foundation.Grid.Classic.GridCommons')
## GridCommons.Intersect(long[][], long) Method
Finds conformal cell neighborings;  
```csharp
private static long Intersect(long[][] B, long j_cell_myself);
```
#### Parameters
<a name='BoSSS_Foundation_Grid_Classic_GridCommons_Intersect(long_____long)_B'></a>
`B` [System.Int64](https://docs.microsoft.com/en-us/dotnet/api/System.Int64 'System.Int64')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
For each vertex of some cell face, the global indices of all cells  
which use that vertex  
- 1st index: face vertex index  
- 2nd index: enumeration  
- content: global cell index  
  
<a name='BoSSS_Foundation_Grid_Classic_GridCommons_Intersect(long_____long)_j_cell_myself'></a>
`j_cell_myself` [System.Int64](https://docs.microsoft.com/en-us/dotnet/api/System.Int64 'System.Int64')  
global cell index  
  
#### Returns
[System.Int64](https://docs.microsoft.com/en-us/dotnet/api/System.Int64 'System.Int64')  
Either the global index of a neighbor cell, or a negative number if  
there is no neighbor.  
