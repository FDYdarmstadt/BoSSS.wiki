#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Grid.Classic](BoSSS_Foundation_Grid_Classic.md 'BoSSS.Foundation.Grid.Classic').[GridData](GridData.md 'BoSSS.Foundation.Grid.Classic.GridData').[CellData](GridData_CellData.md 'BoSSS.Foundation.Grid.Classic.GridData.CellData')
## GridData.CellData.GetEdgesForFace(int, int, int, int[]) Method
Finds all edges for a specific face of a cell  
```csharp
public int GetEdgesForFace(int jCell, int iFace, out int InOrOut, out int[] MoreEdges);
```
#### Parameters
<a name='BoSSS_Foundation_Grid_Classic_GridData_CellData_GetEdgesForFace(int_int_int_int__)_jCell'></a>
`jCell` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
cell index
  
<a name='BoSSS_Foundation_Grid_Classic_GridData_CellData_GetEdgesForFace(int_int_int_int__)_iFace'></a>
`iFace` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
face index ([NoOfFaces](RefElement_NoOfFaces.md 'BoSSS.Foundation.Grid.RefElements.RefElement.NoOfFaces'))
  
<a name='BoSSS_Foundation_Grid_Classic_GridData_CellData_GetEdgesForFace(int_int_int_int__)_InOrOut'></a>
`InOrOut` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
- 0 if [jCell](GridData_CellData_GetEdgesForFace_AjF2I_bwJj2Ek+1i7Px7ig.md#BoSSS_Foundation_Grid_Classic_GridData_CellData_GetEdgesForFace(int_int_int_int__)_jCell 'BoSSS.Foundation.Grid.Classic.GridData.CellData.GetEdgesForFace(int, int, int, int[]).jCell') is the IN-cell w.r.t. the found edge  
- 1 if [jCell](GridData_CellData_GetEdgesForFace_AjF2I_bwJj2Ek+1i7Px7ig.md#BoSSS_Foundation_Grid_Classic_GridData_CellData_GetEdgesForFace(int_int_int_int__)_jCell 'BoSSS.Foundation.Grid.Classic.GridData.CellData.GetEdgesForFace(int, int, int, int[]).jCell') is the OUT-cell w.r.t. the found edge  
  
<a name='BoSSS_Foundation_Grid_Classic_GridData_CellData_GetEdgesForFace(int_int_int_int__)_MoreEdges'></a>
`MoreEdges` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
Only used for hanging nodes:  
If there is more than one edge on the face, the indices of all edges in addition to the return value  
  
#### Returns
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
the first found edge on the face; if there are no hanging node, this is typically the only edge.  
