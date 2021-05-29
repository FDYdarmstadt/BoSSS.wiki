#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Grid.Classic](BoSSS_Foundation_Grid_Classic.md 'BoSSS.Foundation.Grid.Classic').[GridCommons](GridCommons.md 'BoSSS.Foundation.Grid.Classic.GridCommons')
## GridCommons.ConstructPeriodicEdgeTrafo(Vector[], Vector, Vector[], Vector, byte) Method
Periodic boundary conditions are treated by connecting an "outlet"  
with some "inlet". Beside the cell neighborship relations (see  
[CellNeighbours](GridData_CellData_CellNeighbours.md 'BoSSS.Foundation.Grid.Classic.GridData.CellData.CellNeighbours')) an linear  
transformation must be provided which maps an affine-linear  
manifold A (the "outlet") of dimension D-1 (D denotes the spatial  
dimension) to another affine-linear manifold B (the "inlet"). (Note  
that the terms "outlet" and "inlet" are exchangeable.)  
```csharp
public void ConstructPeriodicEdgeTrafo(ilPSP.Vector[] X1, ilPSP.Vector N1, ilPSP.Vector[] X2, ilPSP.Vector N2, out byte PeriodicTrafo_Tag);
```
#### Parameters
<a name='BoSSS_Foundation_Grid_Classic_GridCommons_ConstructPeriodicEdgeTrafo(ilPSP_Vector___ilPSP_Vector_ilPSP_Vector___ilPSP_Vector_byte)_X1'></a>
`X1` [ilPSP.Vector](https://docs.microsoft.com/en-us/dotnet/api/ilPSP.Vector 'ilPSP.Vector')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
D pairwise different vectors, each d-dimensional, that specify the  
affine-linear manifold A;  
  
<a name='BoSSS_Foundation_Grid_Classic_GridCommons_ConstructPeriodicEdgeTrafo(ilPSP_Vector___ilPSP_Vector_ilPSP_Vector___ilPSP_Vector_byte)_N1'></a>
`N1` [ilPSP.Vector](https://docs.microsoft.com/en-us/dotnet/api/ilPSP.Vector 'ilPSP.Vector')  
normal onto manifold A  
  
<a name='BoSSS_Foundation_Grid_Classic_GridCommons_ConstructPeriodicEdgeTrafo(ilPSP_Vector___ilPSP_Vector_ilPSP_Vector___ilPSP_Vector_byte)_X2'></a>
`X2` [ilPSP.Vector](https://docs.microsoft.com/en-us/dotnet/api/ilPSP.Vector 'ilPSP.Vector')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
the image (i.e. the result when the transformation is applied onto  
the vectors [X1](GridCommons_ConstructPeriodicEdgeTrafo_sQKJnV7GyNwsmkU8KdvZqg.md#BoSSS_Foundation_Grid_Classic_GridCommons_ConstructPeriodicEdgeTrafo(ilPSP_Vector___ilPSP_Vector_ilPSP_Vector___ilPSP_Vector_byte)_X1 'BoSSS.Foundation.Grid.Classic.GridCommons.ConstructPeriodicEdgeTrafo(ilPSP.Vector[], ilPSP.Vector, ilPSP.Vector[], ilPSP.Vector, byte).X1')) of the (unknown)   
transformation in manifold B;   
  
<a name='BoSSS_Foundation_Grid_Classic_GridCommons_ConstructPeriodicEdgeTrafo(ilPSP_Vector___ilPSP_Vector_ilPSP_Vector___ilPSP_Vector_byte)_N2'></a>
`N2` [ilPSP.Vector](https://docs.microsoft.com/en-us/dotnet/api/ilPSP.Vector 'ilPSP.Vector')  
normal onto manifold B  
  
<a name='BoSSS_Foundation_Grid_Classic_GridCommons_ConstructPeriodicEdgeTrafo(ilPSP_Vector___ilPSP_Vector_ilPSP_Vector___ilPSP_Vector_byte)_PeriodicTrafo_Tag'></a>
`PeriodicTrafo_Tag` [System.Byte](https://docs.microsoft.com/en-us/dotnet/api/System.Byte 'System.Byte')  
The edge tag for the periodic transformation  
  
