#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Grid.Classic](BoSSS_Foundation_Grid_Classic.md 'BoSSS.Foundation.Grid.Classic').[GridData](GridData.md 'BoSSS.Foundation.Grid.Classic.GridData').[EdgeData](GridData_EdgeData.md 'BoSSS.Foundation.Grid.Classic.GridData.EdgeData')
## GridData.EdgeData.FaceIntersect(MultidimensionalArray, MultidimensionalArray, AffineTrafo, AffineTrafo, MultidimensionalArray[], bool, bool, AffineTrafo, int) Method
Geometric intersection of non-conformal edges.  
```csharp
internal static bool FaceIntersect(ilPSP.MultidimensionalArray VtxFace1, ilPSP.MultidimensionalArray VtxFace2, BoSSS.Platform.LinAlg.AffineTrafo TrafoEdge, BoSSS.Platform.LinAlg.AffineTrafo InvTrafoEdge, ilPSP.MultidimensionalArray[] VerticesFor_KrefEdge, out bool conformal1, out bool conformal2, out BoSSS.Platform.LinAlg.AffineTrafo NewTrafo, out int EdgeRefElementIndex);
```
#### Parameters
<a name='BoSSS_Foundation_Grid_Classic_GridData_EdgeData_FaceIntersect(ilPSP_MultidimensionalArray_ilPSP_MultidimensionalArray_BoSSS_Platform_LinAlg_AffineTrafo_BoSSS_Platform_LinAlg_AffineTrafo_ilPSP_MultidimensionalArray___bool_bool_BoSSS_Platform_LinAlg_AffineTrafo_int)_VtxFace1'></a>
`VtxFace1` [ilPSP.MultidimensionalArray](https://docs.microsoft.com/en-us/dotnet/api/ilPSP.MultidimensionalArray 'ilPSP.MultidimensionalArray')  
vertices of one face of the first cell (face 1)  
  
<a name='BoSSS_Foundation_Grid_Classic_GridData_EdgeData_FaceIntersect(ilPSP_MultidimensionalArray_ilPSP_MultidimensionalArray_BoSSS_Platform_LinAlg_AffineTrafo_BoSSS_Platform_LinAlg_AffineTrafo_ilPSP_MultidimensionalArray___bool_bool_BoSSS_Platform_LinAlg_AffineTrafo_int)_VtxFace2'></a>
`VtxFace2` [ilPSP.MultidimensionalArray](https://docs.microsoft.com/en-us/dotnet/api/ilPSP.MultidimensionalArray 'ilPSP.MultidimensionalArray')  
vertices of one face of the second cell (face 2)  
  
<a name='BoSSS_Foundation_Grid_Classic_GridData_EdgeData_FaceIntersect(ilPSP_MultidimensionalArray_ilPSP_MultidimensionalArray_BoSSS_Platform_LinAlg_AffineTrafo_BoSSS_Platform_LinAlg_AffineTrafo_ilPSP_MultidimensionalArray___bool_bool_BoSSS_Platform_LinAlg_AffineTrafo_int)_TrafoEdge'></a>
`TrafoEdge` [BoSSS.Platform.LinAlg.AffineTrafo](https://docs.microsoft.com/en-us/dotnet/api/BoSSS.Platform.LinAlg.AffineTrafo 'BoSSS.Platform.LinAlg.AffineTrafo')  
transformation from face 1 to the reference coordinate system  
of cell 1  
  
<a name='BoSSS_Foundation_Grid_Classic_GridData_EdgeData_FaceIntersect(ilPSP_MultidimensionalArray_ilPSP_MultidimensionalArray_BoSSS_Platform_LinAlg_AffineTrafo_BoSSS_Platform_LinAlg_AffineTrafo_ilPSP_MultidimensionalArray___bool_bool_BoSSS_Platform_LinAlg_AffineTrafo_int)_InvTrafoEdge'></a>
`InvTrafoEdge` [BoSSS.Platform.LinAlg.AffineTrafo](https://docs.microsoft.com/en-us/dotnet/api/BoSSS.Platform.LinAlg.AffineTrafo 'BoSSS.Platform.LinAlg.AffineTrafo')  
inverse of [TrafoEdge](GridData_EdgeData_FaceIntersect_UvSK7Y_r4cxSi411Ijdv6g.md#BoSSS_Foundation_Grid_Classic_GridData_EdgeData_FaceIntersect(ilPSP_MultidimensionalArray_ilPSP_MultidimensionalArray_BoSSS_Platform_LinAlg_AffineTrafo_BoSSS_Platform_LinAlg_AffineTrafo_ilPSP_MultidimensionalArray___bool_bool_BoSSS_Platform_LinAlg_AffineTrafo_int)_TrafoEdge 'BoSSS.Foundation.Grid.Classic.GridData.EdgeData.FaceIntersect(ilPSP.MultidimensionalArray, ilPSP.MultidimensionalArray, BoSSS.Platform.LinAlg.AffineTrafo, BoSSS.Platform.LinAlg.AffineTrafo, ilPSP.MultidimensionalArray[], bool, bool, BoSSS.Platform.LinAlg.AffineTrafo, int).TrafoEdge')
  
<a name='BoSSS_Foundation_Grid_Classic_GridData_EdgeData_FaceIntersect(ilPSP_MultidimensionalArray_ilPSP_MultidimensionalArray_BoSSS_Platform_LinAlg_AffineTrafo_BoSSS_Platform_LinAlg_AffineTrafo_ilPSP_MultidimensionalArray___bool_bool_BoSSS_Platform_LinAlg_AffineTrafo_int)_VerticesFor_KrefEdge'></a>
`VerticesFor_KrefEdge` [ilPSP.MultidimensionalArray](https://docs.microsoft.com/en-us/dotnet/api/ilPSP.MultidimensionalArray 'ilPSP.MultidimensionalArray')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
How many vertices the i-th edge element have?  
  
<a name='BoSSS_Foundation_Grid_Classic_GridData_EdgeData_FaceIntersect(ilPSP_MultidimensionalArray_ilPSP_MultidimensionalArray_BoSSS_Platform_LinAlg_AffineTrafo_BoSSS_Platform_LinAlg_AffineTrafo_ilPSP_MultidimensionalArray___bool_bool_BoSSS_Platform_LinAlg_AffineTrafo_int)_conformal1'></a>
`conformal1` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
true, if face 1 is fully enclosed by face  2  
  
<a name='BoSSS_Foundation_Grid_Classic_GridData_EdgeData_FaceIntersect(ilPSP_MultidimensionalArray_ilPSP_MultidimensionalArray_BoSSS_Platform_LinAlg_AffineTrafo_BoSSS_Platform_LinAlg_AffineTrafo_ilPSP_MultidimensionalArray___bool_bool_BoSSS_Platform_LinAlg_AffineTrafo_int)_conformal2'></a>
`conformal2` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
true, if face 2 is fully enclosed by face 1  
  
<a name='BoSSS_Foundation_Grid_Classic_GridData_EdgeData_FaceIntersect(ilPSP_MultidimensionalArray_ilPSP_MultidimensionalArray_BoSSS_Platform_LinAlg_AffineTrafo_BoSSS_Platform_LinAlg_AffineTrafo_ilPSP_MultidimensionalArray___bool_bool_BoSSS_Platform_LinAlg_AffineTrafo_int)_NewTrafo'></a>
`NewTrafo` [BoSSS.Platform.LinAlg.AffineTrafo](https://docs.microsoft.com/en-us/dotnet/api/BoSSS.Platform.LinAlg.AffineTrafo 'BoSSS.Platform.LinAlg.AffineTrafo')  
transformation from the intersection of both faces to the   
reference coordinate system (in which  
[VtxFace1](GridData_EdgeData_FaceIntersect_UvSK7Y_r4cxSi411Ijdv6g.md#BoSSS_Foundation_Grid_Classic_GridData_EdgeData_FaceIntersect(ilPSP_MultidimensionalArray_ilPSP_MultidimensionalArray_BoSSS_Platform_LinAlg_AffineTrafo_BoSSS_Platform_LinAlg_AffineTrafo_ilPSP_MultidimensionalArray___bool_bool_BoSSS_Platform_LinAlg_AffineTrafo_int)_VtxFace1 'BoSSS.Foundation.Grid.Classic.GridData.EdgeData.FaceIntersect(ilPSP.MultidimensionalArray, ilPSP.MultidimensionalArray, BoSSS.Platform.LinAlg.AffineTrafo, BoSSS.Platform.LinAlg.AffineTrafo, ilPSP.MultidimensionalArray[], bool, bool, BoSSS.Platform.LinAlg.AffineTrafo, int).VtxFace1') and [VtxFace2](GridData_EdgeData_FaceIntersect_UvSK7Y_r4cxSi411Ijdv6g.md#BoSSS_Foundation_Grid_Classic_GridData_EdgeData_FaceIntersect(ilPSP_MultidimensionalArray_ilPSP_MultidimensionalArray_BoSSS_Platform_LinAlg_AffineTrafo_BoSSS_Platform_LinAlg_AffineTrafo_ilPSP_MultidimensionalArray___bool_bool_BoSSS_Platform_LinAlg_AffineTrafo_int)_VtxFace2 'BoSSS.Foundation.Grid.Classic.GridData.EdgeData.FaceIntersect(ilPSP.MultidimensionalArray, ilPSP.MultidimensionalArray, BoSSS.Platform.LinAlg.AffineTrafo, BoSSS.Platform.LinAlg.AffineTrafo, ilPSP.MultidimensionalArray[], bool, bool, BoSSS.Platform.LinAlg.AffineTrafo, int).VtxFace2')  
are defined).  
  
<a name='BoSSS_Foundation_Grid_Classic_GridData_EdgeData_FaceIntersect(ilPSP_MultidimensionalArray_ilPSP_MultidimensionalArray_BoSSS_Platform_LinAlg_AffineTrafo_BoSSS_Platform_LinAlg_AffineTrafo_ilPSP_MultidimensionalArray___bool_bool_BoSSS_Platform_LinAlg_AffineTrafo_int)_EdgeRefElementIndex'></a>
`EdgeRefElementIndex` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
on exit, the index of the reference element for the edge,  
i.e. index into [EdgeRefElements](GridData_EdgeData_EdgeRefElements.md 'BoSSS.Foundation.Grid.Classic.GridData.EdgeData.EdgeRefElements').  
  
#### Returns
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
true, if the intersection of face 1 and 2 is non-empty.  
