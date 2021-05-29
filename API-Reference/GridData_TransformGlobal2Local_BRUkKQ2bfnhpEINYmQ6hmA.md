#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Grid.Classic](BoSSS_Foundation_Grid_Classic.md 'BoSSS.Foundation.Grid.Classic').[GridData](GridData.md 'BoSSS.Foundation.Grid.Classic.GridData')
## GridData.TransformGlobal2Local(MultidimensionalArray, MultidimensionalArray, int, bool[]) Method
transforms vertices from the global coordinate system  
the local coordinate systems   
of cells  
[jCell](GridData_TransformGlobal2Local_BRUkKQ2bfnhpEINYmQ6hmA.md#BoSSS_Foundation_Grid_Classic_GridData_TransformGlobal2Local(ilPSP_MultidimensionalArray_ilPSP_MultidimensionalArray_int_bool__)_jCell 'BoSSS.Foundation.Grid.Classic.GridData.TransformGlobal2Local(ilPSP.MultidimensionalArray, ilPSP.MultidimensionalArray, int, bool[]).jCell').  
```csharp
public void TransformGlobal2Local(ilPSP.MultidimensionalArray GlobalVerticesIn, ilPSP.MultidimensionalArray LocalVerticesOut, int jCell, bool[] NewtonConvergence);
```
#### Parameters
<a name='BoSSS_Foundation_Grid_Classic_GridData_TransformGlobal2Local(ilPSP_MultidimensionalArray_ilPSP_MultidimensionalArray_int_bool__)_GlobalVerticesIn'></a>
`GlobalVerticesIn` [ilPSP.MultidimensionalArray](https://docs.microsoft.com/en-us/dotnet/api/ilPSP.MultidimensionalArray 'ilPSP.MultidimensionalArray')  
Input; vertices in the global coordinate system;  
<list type="bullet">
  <item>1st index: vertex index;</item>
  <item>
              2nd index: spatial coordinate index 0 for 1D and 0,1 for 2D and
              0,1,2 for 3D;
              </item>
</list>
  
<a name='BoSSS_Foundation_Grid_Classic_GridData_TransformGlobal2Local(ilPSP_MultidimensionalArray_ilPSP_MultidimensionalArray_int_bool__)_LocalVerticesOut'></a>
`LocalVerticesOut` [ilPSP.MultidimensionalArray](https://docs.microsoft.com/en-us/dotnet/api/ilPSP.MultidimensionalArray 'ilPSP.MultidimensionalArray')  
Output; the vertices form [GlobalVerticesIn](GridData_TransformGlobal2Local_BRUkKQ2bfnhpEINYmQ6hmA.md#BoSSS_Foundation_Grid_Classic_GridData_TransformGlobal2Local(ilPSP_MultidimensionalArray_ilPSP_MultidimensionalArray_int_bool__)_GlobalVerticesIn 'BoSSS.Foundation.Grid.Classic.GridData.TransformGlobal2Local(ilPSP.MultidimensionalArray, ilPSP.MultidimensionalArray, int, bool[]).GlobalVerticesIn'),  
transformed to local coordinates;  
<list type="bullet">
  <item>
                1st index: vertex index, corresponds with the 1st index of
                <paramref name="GlobalVerticesIn" />;
              </item>
  <item>
                2nd index: spatial coordinate index 0 for 1D and 0,1 for 2D and
                0,1,2 for 3D;
              </item>
</list>
  
<a name='BoSSS_Foundation_Grid_Classic_GridData_TransformGlobal2Local(ilPSP_MultidimensionalArray_ilPSP_MultidimensionalArray_int_bool__)_jCell'></a>
`jCell` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
local cell index of the cell to transform
  
<a name='BoSSS_Foundation_Grid_Classic_GridData_TransformGlobal2Local(ilPSP_MultidimensionalArray_ilPSP_MultidimensionalArray_int_bool__)_NewtonConvergence'></a>
`NewtonConvergence` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
  

Implements [TransformGlobal2Local(MultidimensionalArray, MultidimensionalArray, int, bool[])](IGridData_TransformGlobal2Local_hOmcJXbCJ3P_GpLafSMYbA.md 'BoSSS.Foundation.Grid.IGridData.TransformGlobal2Local(ilPSP.MultidimensionalArray, ilPSP.MultidimensionalArray, int, bool[])')  
