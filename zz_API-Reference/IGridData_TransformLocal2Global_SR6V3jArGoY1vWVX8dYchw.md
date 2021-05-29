#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Grid](BoSSS_Foundation_Grid.md 'BoSSS.Foundation.Grid').[IGridData](IGridData.md 'BoSSS.Foundation.Grid.IGridData')
## IGridData.TransformLocal2Global(MultidimensionalArray, MultidimensionalArray, int) Method
transforms vertices from the local coordinate system of cells [jCell](IGridData_TransformLocal2Global_SR6V3jArGoY1vWVX8dYchw.md#BoSSS_Foundation_Grid_IGridData_TransformLocal2Global(ilPSP_MultidimensionalArray_ilPSP_MultidimensionalArray_int)_jCell 'BoSSS.Foundation.Grid.IGridData.TransformLocal2Global(ilPSP.MultidimensionalArray, ilPSP.MultidimensionalArray, int).jCell')  
to global coordinates;  
```csharp
void TransformLocal2Global(ilPSP.MultidimensionalArray LocalVerticesIn, ilPSP.MultidimensionalArray GlobalVerticesOut, int jCell);
```
#### Parameters
<a name='BoSSS_Foundation_Grid_IGridData_TransformLocal2Global(ilPSP_MultidimensionalArray_ilPSP_MultidimensionalArray_int)_LocalVerticesIn'></a>
`LocalVerticesIn` [ilPSP.MultidimensionalArray](https://docs.microsoft.com/en-us/dotnet/api/ilPSP.MultidimensionalArray 'ilPSP.MultidimensionalArray')  
Input; vertices in the local coordinate system of a cell;  
<list type="bullet">
  <item>1st index: vertex index;</item>
  <item>2nd index: spatial coordinate index 0 for 1D and 0,1 for 2D and 0,1,2 for 3D;</item>
</list>
  
<a name='BoSSS_Foundation_Grid_IGridData_TransformLocal2Global(ilPSP_MultidimensionalArray_ilPSP_MultidimensionalArray_int)_GlobalVerticesOut'></a>
`GlobalVerticesOut` [ilPSP.MultidimensionalArray](https://docs.microsoft.com/en-us/dotnet/api/ilPSP.MultidimensionalArray 'ilPSP.MultidimensionalArray')  
Output; the vertices form [LocalVerticesIn](IGridData_TransformLocal2Global_SR6V3jArGoY1vWVX8dYchw.md#BoSSS_Foundation_Grid_IGridData_TransformLocal2Global(ilPSP_MultidimensionalArray_ilPSP_MultidimensionalArray_int)_LocalVerticesIn 'BoSSS.Foundation.Grid.IGridData.TransformLocal2Global(ilPSP.MultidimensionalArray, ilPSP.MultidimensionalArray, int).LocalVerticesIn'), transformed to global  
coordinates;  
<list type="bullet">
  <item>
                1st index: vertex index, corresponds with the 1st index of <paramref name="LocalVerticesIn" />;
              </item>
  <item>
                2nd index: spatial coordinate index 0 for 1D and 0,1 for 2D and 0,1,2 for 3D;
              </item>
</list>
  
<a name='BoSSS_Foundation_Grid_IGridData_TransformLocal2Global(ilPSP_MultidimensionalArray_ilPSP_MultidimensionalArray_int)_jCell'></a>
`jCell` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
local cell index of the cell to transform
  
