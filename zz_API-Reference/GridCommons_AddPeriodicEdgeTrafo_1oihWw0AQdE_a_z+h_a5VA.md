#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Grid.Classic](BoSSS_Foundation_Grid_Classic.md 'BoSSS.Foundation.Grid.Classic').[GridCommons](GridCommons.md 'BoSSS.Foundation.Grid.Classic.GridCommons')
## GridCommons.AddPeriodicEdgeTrafo(AffineTrafo) Method
Periodic boundary conditions are treated by connecting an "outlet"  
with some "inlet". Beside the cell neighborship relations (see  
[CellNeighbours](GridData_CellData_CellNeighbours.md 'BoSSS.Foundation.Grid.Classic.GridData.CellData.CellNeighbours')) an linear  
transformation must be provided which maps an affine-linear  
manifold A (the "outlet") of dimension D-1 (D denotes the spatial  
dimension) to another affine-linear manifold B (the "inlet"). (Note  
that the terms "outlet" and "inlet" are exchangeable.)  
```csharp
public byte AddPeriodicEdgeTrafo(BoSSS.Platform.LinAlg.AffineTrafo periodicTrafo);
```
#### Parameters
<a name='BoSSS_Foundation_Grid_Classic_GridCommons_AddPeriodicEdgeTrafo(BoSSS_Platform_LinAlg_AffineTrafo)_periodicTrafo'></a>
`periodicTrafo` [BoSSS.Platform.LinAlg.AffineTrafo](https://docs.microsoft.com/en-us/dotnet/api/BoSSS.Platform.LinAlg.AffineTrafo 'BoSSS.Platform.LinAlg.AffineTrafo')  
Transformation from "inlet" to "outlet" pair  
  
#### Returns
[System.Byte](https://docs.microsoft.com/en-us/dotnet/api/System.Byte 'System.Byte')  
