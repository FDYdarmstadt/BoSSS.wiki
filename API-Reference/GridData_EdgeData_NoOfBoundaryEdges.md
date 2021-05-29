#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Grid.Classic](BoSSS_Foundation_Grid_Classic.md 'BoSSS.Foundation.Grid.Classic').[GridData](GridData.md 'BoSSS.Foundation.Grid.Classic.GridData').[EdgeData](GridData_EdgeData.md 'BoSSS.Foundation.Grid.Classic.GridData.EdgeData')
## GridData.EdgeData.NoOfBoundaryEdges Property
Number of edges which lie on the boundary of the physical  
domain i.e. edges which bound to only one cell. This are all  
[CellIndices](GridData_EdgeData_CellIndices.md 'BoSSS.Foundation.Grid.Classic.GridData.EdgeData.CellIndices') from index 0 to this value -1.  
All edges at higher indices bound to two cells.  
```csharp
public int NoOfBoundaryEdges { get; }
```
#### Property Value
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')
