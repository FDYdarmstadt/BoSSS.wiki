#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Grid.Classic](BoSSS_Foundation_Grid_Classic.md 'BoSSS.Foundation.Grid.Classic').[GridData](GridData.md 'BoSSS.Foundation.Grid.Classic.GridData').[VertexData](GridData_VertexData.md 'BoSSS.Foundation.Grid.Classic.GridData.VertexData')
## GridData.VertexData.CollectVertices(GridData, int[][], MultidimensionalArray, double[], bool) Method
Computes a unique list of all nodes/vertices of all cells.  
```csharp
internal static void CollectVertices(BoSSS.Foundation.Grid.Classic.GridData grdDat, out int[][] cellVertices, out ilPSP.MultidimensionalArray vertice, double[] h, bool IncludeExt=false);
```
#### Parameters
<a name='BoSSS_Foundation_Grid_Classic_GridData_VertexData_CollectVertices(BoSSS_Foundation_Grid_Classic_GridData_int_____ilPSP_MultidimensionalArray_double___bool)_grdDat'></a>
`grdDat` [GridData](GridData.md 'BoSSS.Foundation.Grid.Classic.GridData')  
  
<a name='BoSSS_Foundation_Grid_Classic_GridData_VertexData_CollectVertices(BoSSS_Foundation_Grid_Classic_GridData_int_____ilPSP_MultidimensionalArray_double___bool)_cellVertices'></a>
`cellVertices` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
output: indices into the [vertice](GridData_VertexData_CollectVertices_2exDkC9qyGDqOYR3wvCvSQ.md#BoSSS_Foundation_Grid_Classic_GridData_VertexData_CollectVertices(BoSSS_Foundation_Grid_Classic_GridData_int_____ilPSP_MultidimensionalArray_double___bool)_vertice 'BoSSS.Foundation.Grid.Classic.GridData.VertexData.CollectVertices(BoSSS.Foundation.Grid.Classic.GridData, int[][], ilPSP.MultidimensionalArray, double[], bool).vertice')-array.  
1st index: cell index;  
2nd index: vertex index within cell;  
  
<a name='BoSSS_Foundation_Grid_Classic_GridData_VertexData_CollectVertices(BoSSS_Foundation_Grid_Classic_GridData_int_____ilPSP_MultidimensionalArray_double___bool)_vertice'></a>
`vertice` [ilPSP.MultidimensionalArray](https://docs.microsoft.com/en-us/dotnet/api/ilPSP.MultidimensionalArray 'ilPSP.MultidimensionalArray')  
output: the merged vertices, i.e. each vertex from the  
  
<a name='BoSSS_Foundation_Grid_Classic_GridData_VertexData_CollectVertices(BoSSS_Foundation_Grid_Classic_GridData_int_____ilPSP_MultidimensionalArray_double___bool)_h'></a>
`h` [System.Double](https://docs.microsoft.com/en-us/dotnet/api/System.Double 'System.Double')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
cell measure  
  
<a name='BoSSS_Foundation_Grid_Classic_GridData_VertexData_CollectVertices(BoSSS_Foundation_Grid_Classic_GridData_int_____ilPSP_MultidimensionalArray_double___bool)_IncludeExt'></a>
`IncludeExt` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
true, if also external cells should be considered  
  
