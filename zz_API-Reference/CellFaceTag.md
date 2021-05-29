#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Grid.Classic](BoSSS_Foundation_Grid_Classic.md 'BoSSS.Foundation.Grid.Classic')
## CellFaceTag Struct
carries information which is 'tagged' onto the faces of cells  
```csharp
public struct CellFaceTag
```

| Fields | |
| :--- | :--- |
| [ConformalNeighborship](CellFaceTag_ConformalNeighborship.md 'BoSSS.Foundation.Grid.Classic.CellFaceTag.ConformalNeighborship') | True, if the face vertices match 1-to-1 with the face vertices of<br/>some other cell. This information is optional, i.e. if this flag is<br/>set to false, the code will test if the connection to the neighbor<br/>is conformal. However, this causes some performance overhead and<br/>the result depends on certain tolerance thresholds. <br/> |
| [FaceIndex](CellFaceTag_FaceIndex.md 'BoSSS.Foundation.Grid.Classic.CellFaceTag.FaceIndex') | Face index of the owner cell (*not* the cell referenced with [NeighCell_GlobalID](CellFaceTag_NeighCell_GlobalID.md 'BoSSS.Foundation.Grid.Classic.CellFaceTag.NeighCell_GlobalID')).<br/> |
| [NeighCell_GlobalID](CellFaceTag_NeighCell_GlobalID.md 'BoSSS.Foundation.Grid.Classic.CellFaceTag.NeighCell_GlobalID') | Two options, depending on  [EdgeTag](CellFaceTag_EdgeTag.md 'BoSSS.Foundation.Grid.Classic.CellFaceTag.EdgeTag'):<br/>- internal edges or periodic boundaries: the global identification of the neighbor cell, i.e. this entry is non-negative.<br/>- not used for cell face tags that represent boundary conditions: then, this entry should be negative.<br/> |

| Properties | |
| :--- | :--- |
| [EdgeTag](CellFaceTag_EdgeTag.md 'BoSSS.Foundation.Grid.Classic.CellFaceTag.EdgeTag') | Tags (i.e. numbers) which define information for edge (connection<br/>between cells);<br/> |
| [PeriodicInverse](CellFaceTag_PeriodicInverse.md 'BoSSS.Foundation.Grid.Classic.CellFaceTag.PeriodicInverse') | Indicates on which 'side' of the periodic transformation this cell<br/>resides. If false, resides on the side associated with the original<br/>periodic transformation. If true, resides on the side associated<br/>with the inverse of this transformation.<br/> |
