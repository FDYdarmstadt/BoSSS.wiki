#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Grid.Classic](BoSSS_Foundation_Grid_Classic.md 'BoSSS.Foundation.Grid.Classic').[GridData](GridData.md 'BoSSS.Foundation.Grid.Classic.GridData')
## GridData.TransformLocal2Global(MultidimensionalArray, int, int, MultidimensionalArray, int) Method
transforms vertices from the local coordinate system of cells  
[j0](GridData_TransformLocal2Global_9VROfRT3ZK+fDqCtPC3tQw.md#BoSSS_Foundation_Grid_Classic_GridData_TransformLocal2Global(ilPSP_MultidimensionalArray_int_int_ilPSP_MultidimensionalArray_int)_j0 'BoSSS.Foundation.Grid.Classic.GridData.TransformLocal2Global(ilPSP.MultidimensionalArray, int, int, ilPSP.MultidimensionalArray, int).j0') to [j0](GridData_TransformLocal2Global_9VROfRT3ZK+fDqCtPC3tQw.md#BoSSS_Foundation_Grid_Classic_GridData_TransformLocal2Global(ilPSP_MultidimensionalArray_int_int_ilPSP_MultidimensionalArray_int)_j0 'BoSSS.Foundation.Grid.Classic.GridData.TransformLocal2Global(ilPSP.MultidimensionalArray, int, int, ilPSP.MultidimensionalArray, int).j0')+[Len](GridData_TransformLocal2Global_9VROfRT3ZK+fDqCtPC3tQw.md#BoSSS_Foundation_Grid_Classic_GridData_TransformLocal2Global(ilPSP_MultidimensionalArray_int_int_ilPSP_MultidimensionalArray_int)_Len 'BoSSS.Foundation.Grid.Classic.GridData.TransformLocal2Global(ilPSP.MultidimensionalArray, int, int, ilPSP.MultidimensionalArray, int).Len')-1  
to global coordinates;  
```csharp
public void TransformLocal2Global(ilPSP.MultidimensionalArray LocalVerticesIn, int j0, int Len, ilPSP.MultidimensionalArray GlobalVerticesOut, int OutArrayOffset);
```
#### Parameters
<a name='BoSSS_Foundation_Grid_Classic_GridData_TransformLocal2Global(ilPSP_MultidimensionalArray_int_int_ilPSP_MultidimensionalArray_int)_LocalVerticesIn'></a>
`LocalVerticesIn` [ilPSP.MultidimensionalArray](https://docs.microsoft.com/en-us/dotnet/api/ilPSP.MultidimensionalArray 'ilPSP.MultidimensionalArray')  
Input; vertices in the local coordinate system of a cell;  
<list type="bullet">
  <item>1st index: vertex index;</item>
  <item>
              2nd index: spatial coordinate index 0 for 1D and 0,1 for 2D and
              0,1,2 for 3D;
              </item>
</list>
  
<a name='BoSSS_Foundation_Grid_Classic_GridData_TransformLocal2Global(ilPSP_MultidimensionalArray_int_int_ilPSP_MultidimensionalArray_int)_j0'></a>
`j0` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
local cell index of the first cell to transform
  
<a name='BoSSS_Foundation_Grid_Classic_GridData_TransformLocal2Global(ilPSP_MultidimensionalArray_int_int_ilPSP_MultidimensionalArray_int)_Len'></a>
`Len` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
Number of cells to transform
  
<a name='BoSSS_Foundation_Grid_Classic_GridData_TransformLocal2Global(ilPSP_MultidimensionalArray_int_int_ilPSP_MultidimensionalArray_int)_GlobalVerticesOut'></a>
`GlobalVerticesOut` [ilPSP.MultidimensionalArray](https://docs.microsoft.com/en-us/dotnet/api/ilPSP.MultidimensionalArray 'ilPSP.MultidimensionalArray')  
Output; the vertices form [LocalVerticesIn](GridData_TransformLocal2Global_9VROfRT3ZK+fDqCtPC3tQw.md#BoSSS_Foundation_Grid_Classic_GridData_TransformLocal2Global(ilPSP_MultidimensionalArray_int_int_ilPSP_MultidimensionalArray_int)_LocalVerticesIn 'BoSSS.Foundation.Grid.Classic.GridData.TransformLocal2Global(ilPSP.MultidimensionalArray, int, int, ilPSP.MultidimensionalArray, int).LocalVerticesIn'),  
transformed to global coordinates;  
<list type="bullet">
  <item>
                1st index: local cell index minus <paramref name="j0" />, in the
                range of 0 to <paramref name="Len" />-1;
              </item>
  <item>
                2nd index: vertex index, corresponds with the 1st index of
                <paramref name="LocalVerticesIn" />;
              </item>
  <item>
                3rd index: spatial coordinate index 0 for 1D and 0,1 for 2D and
                0,1,2 for 3D;
              </item>
</list>
  
<a name='BoSSS_Foundation_Grid_Classic_GridData_TransformLocal2Global(ilPSP_MultidimensionalArray_int_int_ilPSP_MultidimensionalArray_int)_OutArrayOffset'></a>
`OutArrayOffset` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
an offset into the first index of [GlobalVerticesOut](GridData_TransformLocal2Global_9VROfRT3ZK+fDqCtPC3tQw.md#BoSSS_Foundation_Grid_Classic_GridData_TransformLocal2Global(ilPSP_MultidimensionalArray_int_int_ilPSP_MultidimensionalArray_int)_GlobalVerticesOut 'BoSSS.Foundation.Grid.Classic.GridData.TransformLocal2Global(ilPSP.MultidimensionalArray, int, int, ilPSP.MultidimensionalArray, int).GlobalVerticesOut');  
  

Implements [TransformLocal2Global(MultidimensionalArray, int, int, MultidimensionalArray, int)](IGridData_TransformLocal2Global_SkdT_sfGgWY2_x1f+DG7Dg.md 'BoSSS.Foundation.Grid.IGridData.TransformLocal2Global(ilPSP.MultidimensionalArray, int, int, ilPSP.MultidimensionalArray, int)')  
