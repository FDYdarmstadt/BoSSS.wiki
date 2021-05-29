#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Grid.Classic](BoSSS_Foundation_Grid_Classic.md 'BoSSS.Foundation.Grid.Classic').[GridData](GridData.md 'BoSSS.Foundation.Grid.Classic.GridData').[EdgeData](GridData_EdgeData.md 'BoSSS.Foundation.Grid.Classic.GridData.EdgeData')
## GridData.EdgeData.NoOfInternalEdges Property
internal edges are all edges which do not lie on an external  
cell; All [CellIndices](GridData_EdgeData_CellIndices.md 'BoSSS.Foundation.Grid.Classic.GridData.EdgeData.CellIndices') from index 0 to this value  
are internal, edges at higher indices lie on the inter-process  
border.  
```csharp
public int NoOfInternalEdges { get; }
```
#### Property Value
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')
