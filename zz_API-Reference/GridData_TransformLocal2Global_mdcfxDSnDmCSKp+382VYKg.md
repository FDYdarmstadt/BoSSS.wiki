#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Grid.Classic](BoSSS_Foundation_Grid_Classic.md 'BoSSS.Foundation.Grid.Classic').[GridData](GridData.md 'BoSSS.Foundation.Grid.Classic.GridData')
## GridData.TransformLocal2Global(MultidimensionalArray, MultidimensionalArray, int) Method
transforms vertices from the local coordinate system of cells [jCell](GridData_TransformLocal2Global_mdcfxDSnDmCSKp+382VYKg.md#BoSSS_Foundation_Grid_Classic_GridData_TransformLocal2Global(ilPSP_MultidimensionalArray_ilPSP_MultidimensionalArray_int)_jCell 'BoSSS.Foundation.Grid.Classic.GridData.TransformLocal2Global(ilPSP.MultidimensionalArray, ilPSP.MultidimensionalArray, int).jCell')  
to global coordinates;  
```csharp
public void TransformLocal2Global(ilPSP.MultidimensionalArray LocalVerticesIn, ilPSP.MultidimensionalArray GlobalVerticesOut, int jCell);
```
#### Parameters
<a name='BoSSS_Foundation_Grid_Classic_GridData_TransformLocal2Global(ilPSP_MultidimensionalArray_ilPSP_MultidimensionalArray_int)_LocalVerticesIn'></a>
`LocalVerticesIn` [ilPSP.MultidimensionalArray](https://docs.microsoft.com/en-us/dotnet/api/ilPSP.MultidimensionalArray 'ilPSP.MultidimensionalArray')  
Input; vertices in the local coordinate system of a cell;  
<list type="bullet">
  <item>1st index: vertex index;</item>
  <item>2nd index: spatial coordinate index 0 for 1D and 0,1 for 2D and 0,1,2 for 3D;</item>
</list>
  
<a name='BoSSS_Foundation_Grid_Classic_GridData_TransformLocal2Global(ilPSP_MultidimensionalArray_ilPSP_MultidimensionalArray_int)_GlobalVerticesOut'></a>
`GlobalVerticesOut` [ilPSP.MultidimensionalArray](https://docs.microsoft.com/en-us/dotnet/api/ilPSP.MultidimensionalArray 'ilPSP.MultidimensionalArray')  
Output; the vertices form [LocalVerticesIn](GridData_TransformLocal2Global_mdcfxDSnDmCSKp+382VYKg.md#BoSSS_Foundation_Grid_Classic_GridData_TransformLocal2Global(ilPSP_MultidimensionalArray_ilPSP_MultidimensionalArray_int)_LocalVerticesIn 'BoSSS.Foundation.Grid.Classic.GridData.TransformLocal2Global(ilPSP.MultidimensionalArray, ilPSP.MultidimensionalArray, int).LocalVerticesIn'), transformed to global  
coordinates;  
<list type="bullet">
  <item>
                1st index: vertex index, corresponds with the 1st index of <paramref name="LocalVerticesIn" />;
              </item>
  <item>
                2nd index: spatial coordinate index 0 for 1D and 0,1 for 2D and 0,1,2 for 3D;
              </item>
</list>
  
<a name='BoSSS_Foundation_Grid_Classic_GridData_TransformLocal2Global(ilPSP_MultidimensionalArray_ilPSP_MultidimensionalArray_int)_jCell'></a>
`jCell` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
local cell index of the cell to transform
  

Implements [TransformLocal2Global(MultidimensionalArray, MultidimensionalArray, int)](IGridData_TransformLocal2Global_SR6V3jArGoY1vWVX8dYchw.md 'BoSSS.Foundation.Grid.IGridData.TransformLocal2Global(ilPSP.MultidimensionalArray, ilPSP.MultidimensionalArray, int)')  
