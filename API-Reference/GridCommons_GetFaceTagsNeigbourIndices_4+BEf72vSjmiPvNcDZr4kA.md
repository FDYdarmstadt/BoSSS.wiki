#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Grid.Classic](BoSSS_Foundation_Grid_Classic.md 'BoSSS.Foundation.Grid.Classic').[GridCommons](GridCommons.md 'BoSSS.Foundation.Grid.Classic.GridCommons')
## GridCommons.GetFaceTagsNeigbourIndices(bool) Method
converts the GlobalID-based neighborship information (GlobalId's  
of the face tags, see[CellFaceTags](Cell_CellFaceTags.md 'BoSSS.Foundation.Grid.Classic.Cell.CellFaceTags') resp.  
[NeighCell_GlobalID](CellFaceTag_NeighCell_GlobalID.md 'BoSSS.Foundation.Grid.Classic.CellFaceTag.NeighCell_GlobalID'))  
into global cell indices  
```csharp
private int[][] GetFaceTagsNeigbourIndices(bool IncludeBcCells);
```
#### Parameters
<a name='BoSSS_Foundation_Grid_Classic_GridCommons_GetFaceTagsNeigbourIndices(bool)_IncludeBcCells'></a>
`IncludeBcCells` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
  
#### Returns
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
content: global cell indices;  
 - 1st index: local cell index  
 - 2nd index: correlates with the ordering of [CellFaceTags](Cell_CellFaceTags.md 'BoSSS.Foundation.Grid.Classic.Cell.CellFaceTags').  
