#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Grid.Classic](BoSSS_Foundation_Grid_Classic.md 'BoSSS.Foundation.Grid.Classic').[GridData](GridData.md 'BoSSS.Foundation.Grid.Classic.GridData')
## GridData.TransformLocal2Global(MultidimensionalArray, int, int, MultidimensionalArray) Method
transforms the [NS](GridData_TransformLocal2Global_1hCj5CAwmT2MjTBAO+Xqrw.md#BoSSS_Foundation_Grid_Classic_GridData_TransformLocal2Global(ilPSP_MultidimensionalArray_int_int_ilPSP_MultidimensionalArray)_NS 'BoSSS.Foundation.Grid.Classic.GridData.TransformLocal2Global(ilPSP.MultidimensionalArray, int, int, ilPSP.MultidimensionalArray).NS')-th node set to global coordinates of  
cell [j0](GridData_TransformLocal2Global_1hCj5CAwmT2MjTBAO+Xqrw.md#BoSSS_Foundation_Grid_Classic_GridData_TransformLocal2Global(ilPSP_MultidimensionalArray_int_int_ilPSP_MultidimensionalArray)_j0 'BoSSS.Foundation.Grid.Classic.GridData.TransformLocal2Global(ilPSP.MultidimensionalArray, int, int, ilPSP.MultidimensionalArray).j0') to [j0](GridData_TransformLocal2Global_1hCj5CAwmT2MjTBAO+Xqrw.md#BoSSS_Foundation_Grid_Classic_GridData_TransformLocal2Global(ilPSP_MultidimensionalArray_int_int_ilPSP_MultidimensionalArray)_j0 'BoSSS.Foundation.Grid.Classic.GridData.TransformLocal2Global(ilPSP.MultidimensionalArray, int, int, ilPSP.MultidimensionalArray).j0')+[Len](GridData_TransformLocal2Global_1hCj5CAwmT2MjTBAO+Xqrw.md#BoSSS_Foundation_Grid_Classic_GridData_TransformLocal2Global(ilPSP_MultidimensionalArray_int_int_ilPSP_MultidimensionalArray)_Len 'BoSSS.Foundation.Grid.Classic.GridData.TransformLocal2Global(ilPSP.MultidimensionalArray, int, int, ilPSP.MultidimensionalArray).Len')-1  
```csharp
public void TransformLocal2Global(ilPSP.MultidimensionalArray NS, int j0, int Len, ilPSP.MultidimensionalArray Nodesglob);
```
#### Parameters
<a name='BoSSS_Foundation_Grid_Classic_GridData_TransformLocal2Global(ilPSP_MultidimensionalArray_int_int_ilPSP_MultidimensionalArray)_NS'></a>
`NS` [ilPSP.MultidimensionalArray](https://docs.microsoft.com/en-us/dotnet/api/ilPSP.MultidimensionalArray 'ilPSP.MultidimensionalArray')  
  
<a name='BoSSS_Foundation_Grid_Classic_GridData_TransformLocal2Global(ilPSP_MultidimensionalArray_int_int_ilPSP_MultidimensionalArray)_j0'></a>
`j0` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
first cell to transform
  
<a name='BoSSS_Foundation_Grid_Classic_GridData_TransformLocal2Global(ilPSP_MultidimensionalArray_int_int_ilPSP_MultidimensionalArray)_Len'></a>
`Len` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
number of cells to transform
  
<a name='BoSSS_Foundation_Grid_Classic_GridData_TransformLocal2Global(ilPSP_MultidimensionalArray_int_int_ilPSP_MultidimensionalArray)_Nodesglob'></a>
`Nodesglob` [ilPSP.MultidimensionalArray](https://docs.microsoft.com/en-us/dotnet/api/ilPSP.MultidimensionalArray 'ilPSP.MultidimensionalArray')  
output, global coordinates;  
<list type="bullet">
  <item>
                1st index: local cell index minus <paramref name="j0" />, in the
                range of 0 to <paramref name="Len" />-1;
              </item>
  <item>
                2nd index: vertex index, corresponds with the 1st index of the
                local nodes references by <paramref name="NS" /></item>
  <item>
                3rd index: spatial coordinate index 0 for 1D and 0,1 for 2D and
                0,1,2 for 3D;
              </item>
</list>
  

Implements [TransformLocal2Global(MultidimensionalArray, int, int, MultidimensionalArray)](IGridData_TransformLocal2Global_Lxu+J8OniYXYjdyrC6_V3g.md 'BoSSS.Foundation.Grid.IGridData.TransformLocal2Global(ilPSP.MultidimensionalArray, int, int, ilPSP.MultidimensionalArray)')  
