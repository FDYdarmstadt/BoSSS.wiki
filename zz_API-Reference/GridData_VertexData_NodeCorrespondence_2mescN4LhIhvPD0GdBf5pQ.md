#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Grid.Classic](BoSSS_Foundation_Grid_Classic.md 'BoSSS.Foundation.Grid.Classic').[GridData](GridData.md 'BoSSS.Foundation.Grid.Classic.GridData').[VertexData](GridData_VertexData.md 'BoSSS.Foundation.Grid.Classic.GridData.VertexData')
## GridData.VertexData.NodeCorrespondence(MultidimensionalArray, AffineTrafo, MultidimensionalArray, double) Method
Geometrical matching of nodes.  
```csharp
private static int[] NodeCorrespondence(ilPSP.MultidimensionalArray NodesIn, BoSSS.Platform.LinAlg.AffineTrafo ict, ilPSP.MultidimensionalArray NodesOut, double Tol);
```
#### Parameters
<a name='BoSSS_Foundation_Grid_Classic_GridData_VertexData_NodeCorrespondence(ilPSP_MultidimensionalArray_BoSSS_Platform_LinAlg_AffineTrafo_ilPSP_MultidimensionalArray_double)_NodesIn'></a>
`NodesIn` [ilPSP.MultidimensionalArray](https://docs.microsoft.com/en-us/dotnet/api/ilPSP.MultidimensionalArray 'ilPSP.MultidimensionalArray')  
First set of nodes.  
  
<a name='BoSSS_Foundation_Grid_Classic_GridData_VertexData_NodeCorrespondence(ilPSP_MultidimensionalArray_BoSSS_Platform_LinAlg_AffineTrafo_ilPSP_MultidimensionalArray_double)_ict'></a>
`ict` [BoSSS.Platform.LinAlg.AffineTrafo](https://docs.microsoft.com/en-us/dotnet/api/BoSSS.Platform.LinAlg.AffineTrafo 'BoSSS.Platform.LinAlg.AffineTrafo')  
  
<a name='BoSSS_Foundation_Grid_Classic_GridData_VertexData_NodeCorrespondence(ilPSP_MultidimensionalArray_BoSSS_Platform_LinAlg_AffineTrafo_ilPSP_MultidimensionalArray_double)_NodesOut'></a>
`NodesOut` [ilPSP.MultidimensionalArray](https://docs.microsoft.com/en-us/dotnet/api/ilPSP.MultidimensionalArray 'ilPSP.MultidimensionalArray')  
second set of nodes.  
  
<a name='BoSSS_Foundation_Grid_Classic_GridData_VertexData_NodeCorrespondence(ilPSP_MultidimensionalArray_BoSSS_Platform_LinAlg_AffineTrafo_ilPSP_MultidimensionalArray_double)_Tol'></a>
`Tol` [System.Double](https://docs.microsoft.com/en-us/dotnet/api/System.Double 'System.Double')  
Some tolerance  
  
#### Returns
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
A permutation R, so that for all valid indices k,   
[NodesOut](GridData_VertexData_NodeCorrespondence_2mescN4LhIhvPD0GdBf5pQ.md#BoSSS_Foundation_Grid_Classic_GridData_VertexData_NodeCorrespondence(ilPSP_MultidimensionalArray_BoSSS_Platform_LinAlg_AffineTrafo_ilPSP_MultidimensionalArray_double)_NodesOut 'BoSSS.Foundation.Grid.Classic.GridData.VertexData.NodeCorrespondence(ilPSP.MultidimensionalArray, BoSSS.Platform.LinAlg.AffineTrafo, ilPSP.MultidimensionalArray, double).NodesOut')[R[k]] == [ict](GridData_VertexData_NodeCorrespondence_2mescN4LhIhvPD0GdBf5pQ.md#BoSSS_Foundation_Grid_Classic_GridData_VertexData_NodeCorrespondence(ilPSP_MultidimensionalArray_BoSSS_Platform_LinAlg_AffineTrafo_ilPSP_MultidimensionalArray_double)_ict 'BoSSS.Foundation.Grid.Classic.GridData.VertexData.NodeCorrespondence(ilPSP.MultidimensionalArray, BoSSS.Platform.LinAlg.AffineTrafo, ilPSP.MultidimensionalArray, double).ict')([NodesIn](GridData_VertexData_NodeCorrespondence_2mescN4LhIhvPD0GdBf5pQ.md#BoSSS_Foundation_Grid_Classic_GridData_VertexData_NodeCorrespondence(ilPSP_MultidimensionalArray_BoSSS_Platform_LinAlg_AffineTrafo_ilPSP_MultidimensionalArray_double)_NodesIn 'BoSSS.Foundation.Grid.Classic.GridData.VertexData.NodeCorrespondence(ilPSP.MultidimensionalArray, BoSSS.Platform.LinAlg.AffineTrafo, ilPSP.MultidimensionalArray, double).NodesIn')[k]).  
