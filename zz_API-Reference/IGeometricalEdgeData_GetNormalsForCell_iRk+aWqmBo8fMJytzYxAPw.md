#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Grid](BoSSS_Foundation_Grid.md 'BoSSS.Foundation.Grid').[IGeometricalEdgeData](IGeometricalEdgeData.md 'BoSSS.Foundation.Grid.IGeometricalEdgeData')
## IGeometricalEdgeData.GetNormalsForCell(NodeSet, int, int, MultidimensionalArray) Method
Computes the normals on face [iFace](IGeometricalEdgeData_GetNormalsForCell_iRk+aWqmBo8fMJytzYxAPw.md#BoSSS_Foundation_Grid_IGeometricalEdgeData_GetNormalsForCell(BoSSS_Foundation_NodeSet_int_int_ilPSP_MultidimensionalArray)_iFace 'BoSSS.Foundation.Grid.IGeometricalEdgeData.GetNormalsForCell(BoSSS.Foundation.NodeSet, int, int, ilPSP.MultidimensionalArray).iFace') in the  
volume coordinate system of a given cell  
[jCell](IGeometricalEdgeData_GetNormalsForCell_iRk+aWqmBo8fMJytzYxAPw.md#BoSSS_Foundation_Grid_IGeometricalEdgeData_GetNormalsForCell(BoSSS_Foundation_NodeSet_int_int_ilPSP_MultidimensionalArray)_jCell 'BoSSS.Foundation.Grid.IGeometricalEdgeData.GetNormalsForCell(BoSSS.Foundation.NodeSet, int, int, ilPSP.MultidimensionalArray).jCell') at the given [Nodes](IGeometricalEdgeData_GetNormalsForCell_iRk+aWqmBo8fMJytzYxAPw.md#BoSSS_Foundation_Grid_IGeometricalEdgeData_GetNormalsForCell(BoSSS_Foundation_NodeSet_int_int_ilPSP_MultidimensionalArray)_Nodes 'BoSSS.Foundation.Grid.IGeometricalEdgeData.GetNormalsForCell(BoSSS.Foundation.NodeSet, int, int, ilPSP.MultidimensionalArray).Nodes')  
and writes the result into [NormalsOut](IGeometricalEdgeData_GetNormalsForCell_iRk+aWqmBo8fMJytzYxAPw.md#BoSSS_Foundation_Grid_IGeometricalEdgeData_GetNormalsForCell(BoSSS_Foundation_NodeSet_int_int_ilPSP_MultidimensionalArray)_NormalsOut 'BoSSS.Foundation.Grid.IGeometricalEdgeData.GetNormalsForCell(BoSSS.Foundation.NodeSet, int, int, ilPSP.MultidimensionalArray).NormalsOut')
```csharp
void GetNormalsForCell(BoSSS.Foundation.NodeSet Nodes, int jCell, int iFace, ilPSP.MultidimensionalArray NormalsOut);
```
#### Parameters
<a name='BoSSS_Foundation_Grid_IGeometricalEdgeData_GetNormalsForCell(BoSSS_Foundation_NodeSet_int_int_ilPSP_MultidimensionalArray)_Nodes'></a>
`Nodes` [NodeSet](NodeSet.md 'BoSSS.Foundation.NodeSet')  
Evaluation nodes  
<list type="bullet">
  <item>1st index: Node index</item>
  <item>2nd index: Spatial dimension</item>
</list>
  
<a name='BoSSS_Foundation_Grid_IGeometricalEdgeData_GetNormalsForCell(BoSSS_Foundation_NodeSet_int_int_ilPSP_MultidimensionalArray)_jCell'></a>
`jCell` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
Cell index
  
<a name='BoSSS_Foundation_Grid_IGeometricalEdgeData_GetNormalsForCell(BoSSS_Foundation_NodeSet_int_int_ilPSP_MultidimensionalArray)_iFace'></a>
`iFace` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
Face index
  
<a name='BoSSS_Foundation_Grid_IGeometricalEdgeData_GetNormalsForCell(BoSSS_Foundation_NodeSet_int_int_ilPSP_MultidimensionalArray)_NormalsOut'></a>
`NormalsOut` [ilPSP.MultidimensionalArray](https://docs.microsoft.com/en-us/dotnet/api/ilPSP.MultidimensionalArray 'ilPSP.MultidimensionalArray')  
<list type="bullet">
  <item>1st index: cell index</item>
  <item>2nd index: Node index</item>
  <item>3rd index: Spatial dimension</item>
</list>
  
