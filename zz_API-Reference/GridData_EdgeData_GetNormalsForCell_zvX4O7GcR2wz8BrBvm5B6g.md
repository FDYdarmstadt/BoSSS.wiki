#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Grid.Classic](BoSSS_Foundation_Grid_Classic.md 'BoSSS.Foundation.Grid.Classic').[GridData](GridData.md 'BoSSS.Foundation.Grid.Classic.GridData').[EdgeData](GridData_EdgeData.md 'BoSSS.Foundation.Grid.Classic.GridData.EdgeData')
## GridData.EdgeData.GetNormalsForCell(NodeSet, int, int, MultidimensionalArray, MultidimensionalArray, int) Method
Computes the normals on face [iFace](GridData_EdgeData_GetNormalsForCell_zvX4O7GcR2wz8BrBvm5B6g.md#BoSSS_Foundation_Grid_Classic_GridData_EdgeData_GetNormalsForCell(BoSSS_Foundation_NodeSet_int_int_ilPSP_MultidimensionalArray_ilPSP_MultidimensionalArray_int)_iFace 'BoSSS.Foundation.Grid.Classic.GridData.EdgeData.GetNormalsForCell(BoSSS.Foundation.NodeSet, int, int, ilPSP.MultidimensionalArray, ilPSP.MultidimensionalArray, int).iFace') in the  
volume coordinate system of a given cell  
[jCell](GridData_EdgeData_GetNormalsForCell_zvX4O7GcR2wz8BrBvm5B6g.md#BoSSS_Foundation_Grid_Classic_GridData_EdgeData_GetNormalsForCell(BoSSS_Foundation_NodeSet_int_int_ilPSP_MultidimensionalArray_ilPSP_MultidimensionalArray_int)_jCell 'BoSSS.Foundation.Grid.Classic.GridData.EdgeData.GetNormalsForCell(BoSSS.Foundation.NodeSet, int, int, ilPSP.MultidimensionalArray, ilPSP.MultidimensionalArray, int).jCell') at the given [Nodes](GridData_EdgeData_GetNormalsForCell_zvX4O7GcR2wz8BrBvm5B6g.md#BoSSS_Foundation_Grid_Classic_GridData_EdgeData_GetNormalsForCell(BoSSS_Foundation_NodeSet_int_int_ilPSP_MultidimensionalArray_ilPSP_MultidimensionalArray_int)_Nodes 'BoSSS.Foundation.Grid.Classic.GridData.EdgeData.GetNormalsForCell(BoSSS.Foundation.NodeSet, int, int, ilPSP.MultidimensionalArray, ilPSP.MultidimensionalArray, int).Nodes')  
and writes the result into [NormalsOut](GridData_EdgeData_GetNormalsForCell_zvX4O7GcR2wz8BrBvm5B6g.md#BoSSS_Foundation_Grid_Classic_GridData_EdgeData_GetNormalsForCell(BoSSS_Foundation_NodeSet_int_int_ilPSP_MultidimensionalArray_ilPSP_MultidimensionalArray_int)_NormalsOut 'BoSSS.Foundation.Grid.Classic.GridData.EdgeData.GetNormalsForCell(BoSSS.Foundation.NodeSet, int, int, ilPSP.MultidimensionalArray, ilPSP.MultidimensionalArray, int).NormalsOut')
```csharp
public void GetNormalsForCell(BoSSS.Foundation.NodeSet Nodes, int jCell, int iFace, ilPSP.MultidimensionalArray NormalsOut, ilPSP.MultidimensionalArray QuadMetric, int Offset);
```
#### Parameters
<a name='BoSSS_Foundation_Grid_Classic_GridData_EdgeData_GetNormalsForCell(BoSSS_Foundation_NodeSet_int_int_ilPSP_MultidimensionalArray_ilPSP_MultidimensionalArray_int)_Nodes'></a>
`Nodes` [NodeSet](NodeSet.md 'BoSSS.Foundation.NodeSet')  
Evaluation nodes  
<list type="bullet">
  <item>1st index: Node index</item>
  <item>2nd index: Spatial dimension</item>
</list>
  
<a name='BoSSS_Foundation_Grid_Classic_GridData_EdgeData_GetNormalsForCell(BoSSS_Foundation_NodeSet_int_int_ilPSP_MultidimensionalArray_ilPSP_MultidimensionalArray_int)_jCell'></a>
`jCell` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
Cell index
  
<a name='BoSSS_Foundation_Grid_Classic_GridData_EdgeData_GetNormalsForCell(BoSSS_Foundation_NodeSet_int_int_ilPSP_MultidimensionalArray_ilPSP_MultidimensionalArray_int)_iFace'></a>
`iFace` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
Face index
  
<a name='BoSSS_Foundation_Grid_Classic_GridData_EdgeData_GetNormalsForCell(BoSSS_Foundation_NodeSet_int_int_ilPSP_MultidimensionalArray_ilPSP_MultidimensionalArray_int)_NormalsOut'></a>
`NormalsOut` [ilPSP.MultidimensionalArray](https://docs.microsoft.com/en-us/dotnet/api/ilPSP.MultidimensionalArray 'ilPSP.MultidimensionalArray')  
<list type="bullet">
  <item>1st index: cell index</item>
  <item>2nd index: Node index</item>
  <item>3rd index: Spatial dimension</item>
</list>
  
<a name='BoSSS_Foundation_Grid_Classic_GridData_EdgeData_GetNormalsForCell(BoSSS_Foundation_NodeSet_int_int_ilPSP_MultidimensionalArray_ilPSP_MultidimensionalArray_int)_QuadMetric'></a>
`QuadMetric` [ilPSP.MultidimensionalArray](https://docs.microsoft.com/en-us/dotnet/api/ilPSP.MultidimensionalArray 'ilPSP.MultidimensionalArray')  
A by-product: the integral transformation metric.  
  
<a name='BoSSS_Foundation_Grid_Classic_GridData_EdgeData_GetNormalsForCell(BoSSS_Foundation_NodeSet_int_int_ilPSP_MultidimensionalArray_ilPSP_MultidimensionalArray_int)_Offset'></a>
`Offset` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
An offset into the first entry of [NormalsOut](GridData_EdgeData_GetNormalsForCell_zvX4O7GcR2wz8BrBvm5B6g.md#BoSSS_Foundation_Grid_Classic_GridData_EdgeData_GetNormalsForCell(BoSSS_Foundation_NodeSet_int_int_ilPSP_MultidimensionalArray_ilPSP_MultidimensionalArray_int)_NormalsOut 'BoSSS.Foundation.Grid.Classic.GridData.EdgeData.GetNormalsForCell(BoSSS.Foundation.NodeSet, int, int, ilPSP.MultidimensionalArray, ilPSP.MultidimensionalArray, int).NormalsOut') and [QuadMetric](GridData_EdgeData_GetNormalsForCell_zvX4O7GcR2wz8BrBvm5B6g.md#BoSSS_Foundation_Grid_Classic_GridData_EdgeData_GetNormalsForCell(BoSSS_Foundation_NodeSet_int_int_ilPSP_MultidimensionalArray_ilPSP_MultidimensionalArray_int)_QuadMetric 'BoSSS.Foundation.Grid.Classic.GridData.EdgeData.GetNormalsForCell(BoSSS.Foundation.NodeSet, int, int, ilPSP.MultidimensionalArray, ilPSP.MultidimensionalArray, int).QuadMetric').  
  

Implements [GetNormalsForCell(NodeSet, int, int, MultidimensionalArray, MultidimensionalArray, int)](IGeometricalEdgeData_GetNormalsForCell_zrVhhiQA0e5wrsx70x9IoQ.md 'BoSSS.Foundation.Grid.IGeometricalEdgeData.GetNormalsForCell(BoSSS.Foundation.NodeSet, int, int, ilPSP.MultidimensionalArray, ilPSP.MultidimensionalArray, int)')  
