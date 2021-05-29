#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Grid.Classic](BoSSS_Foundation_Grid_Classic.md 'BoSSS.Foundation.Grid.Classic').[GridData](GridData.md 'BoSSS.Foundation.Grid.Classic.GridData')
## GridData.TransformGlobal2Local(MultidimensionalArray, MultidimensionalArray, int, int, int) Method
transforms vertices from the global coordinate system  
the local coordinate systems   
of cells [j0](GridData_TransformGlobal2Local_yWbps4RMFZquJ+eRRr_jTw.md#BoSSS_Foundation_Grid_Classic_GridData_TransformGlobal2Local(ilPSP_MultidimensionalArray_ilPSP_MultidimensionalArray_int_int_int)_j0 'BoSSS.Foundation.Grid.Classic.GridData.TransformGlobal2Local(ilPSP.MultidimensionalArray, ilPSP.MultidimensionalArray, int, int, int).j0') to [j0](GridData_TransformGlobal2Local_yWbps4RMFZquJ+eRRr_jTw.md#BoSSS_Foundation_Grid_Classic_GridData_TransformGlobal2Local(ilPSP_MultidimensionalArray_ilPSP_MultidimensionalArray_int_int_int)_j0 'BoSSS.Foundation.Grid.Classic.GridData.TransformGlobal2Local(ilPSP.MultidimensionalArray, ilPSP.MultidimensionalArray, int, int, int).j0')+[Len](GridData_TransformGlobal2Local_yWbps4RMFZquJ+eRRr_jTw.md#BoSSS_Foundation_Grid_Classic_GridData_TransformGlobal2Local(ilPSP_MultidimensionalArray_ilPSP_MultidimensionalArray_int_int_int)_Len 'BoSSS.Foundation.Grid.Classic.GridData.TransformGlobal2Local(ilPSP.MultidimensionalArray, ilPSP.MultidimensionalArray, int, int, int).Len')-1.  
```csharp
public void TransformGlobal2Local(ilPSP.MultidimensionalArray GlobalVerticesIn, ilPSP.MultidimensionalArray LocalVerticesOut, int j0, int Len, int OutArrayOffset);
```
#### Parameters
<a name='BoSSS_Foundation_Grid_Classic_GridData_TransformGlobal2Local(ilPSP_MultidimensionalArray_ilPSP_MultidimensionalArray_int_int_int)_GlobalVerticesIn'></a>
`GlobalVerticesIn` [ilPSP.MultidimensionalArray](https://docs.microsoft.com/en-us/dotnet/api/ilPSP.MultidimensionalArray 'ilPSP.MultidimensionalArray')  
Input; vertices in the global coordinate system;  
<list type="bullet">
  <item>1st index: vertex index;</item>
  <item>
              2nd index: spatial coordinate index 0 for 1D and 0,1 for 2D and
              0,1,2 for 3D;
              </item>
</list>
  
<a name='BoSSS_Foundation_Grid_Classic_GridData_TransformGlobal2Local(ilPSP_MultidimensionalArray_ilPSP_MultidimensionalArray_int_int_int)_LocalVerticesOut'></a>
`LocalVerticesOut` [ilPSP.MultidimensionalArray](https://docs.microsoft.com/en-us/dotnet/api/ilPSP.MultidimensionalArray 'ilPSP.MultidimensionalArray')  
Output; the vertices form [GlobalVerticesIn](GridData_TransformGlobal2Local_yWbps4RMFZquJ+eRRr_jTw.md#BoSSS_Foundation_Grid_Classic_GridData_TransformGlobal2Local(ilPSP_MultidimensionalArray_ilPSP_MultidimensionalArray_int_int_int)_GlobalVerticesIn 'BoSSS.Foundation.Grid.Classic.GridData.TransformGlobal2Local(ilPSP.MultidimensionalArray, ilPSP.MultidimensionalArray, int, int, int).GlobalVerticesIn'),  
transformed to local coordinates;  
<list type="bullet">
  <item> 
                1st index: local cell index minus <paramref name="j0" />, in the
                range of 0 to <paramref name="Len" />-1;
              </item>
  <item>
                2nd index: vertex index, corresponds with the 1st index of
                <paramref name="GlobalVerticesIn" />;
              </item>
  <item>
                3rd index: spatial coordinate index 0 for 1D and 0,1 for 2D and
                0,1,2 for 3D;
              </item>
</list>
  
<a name='BoSSS_Foundation_Grid_Classic_GridData_TransformGlobal2Local(ilPSP_MultidimensionalArray_ilPSP_MultidimensionalArray_int_int_int)_j0'></a>
`j0` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
local cell index of the first cell to transform
  
<a name='BoSSS_Foundation_Grid_Classic_GridData_TransformGlobal2Local(ilPSP_MultidimensionalArray_ilPSP_MultidimensionalArray_int_int_int)_Len'></a>
`Len` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
Number of cells to transform
  
<a name='BoSSS_Foundation_Grid_Classic_GridData_TransformGlobal2Local(ilPSP_MultidimensionalArray_ilPSP_MultidimensionalArray_int_int_int)_OutArrayOffset'></a>
`OutArrayOffset` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
an offset into the first index of [LocalVerticesOut](GridData_TransformGlobal2Local_yWbps4RMFZquJ+eRRr_jTw.md#BoSSS_Foundation_Grid_Classic_GridData_TransformGlobal2Local(ilPSP_MultidimensionalArray_ilPSP_MultidimensionalArray_int_int_int)_LocalVerticesOut 'BoSSS.Foundation.Grid.Classic.GridData.TransformGlobal2Local(ilPSP.MultidimensionalArray, ilPSP.MultidimensionalArray, int, int, int).LocalVerticesOut');  
  

Implements [TransformGlobal2Local(MultidimensionalArray, MultidimensionalArray, int, int, int)](IGridData_TransformGlobal2Local_SsJvIf6dZ7f8eZRKI1IEEQ.md 'BoSSS.Foundation.Grid.IGridData.TransformGlobal2Local(ilPSP.MultidimensionalArray, ilPSP.MultidimensionalArray, int, int, int)')  
