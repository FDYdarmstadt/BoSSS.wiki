#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Grid.Classic](BoSSS_Foundation_Grid_Classic.md 'BoSSS.Foundation.Grid.Classic').[CellFaceTag](CellFaceTag.md 'BoSSS.Foundation.Grid.Classic.CellFaceTag')
## CellFaceTag.NeighCell_GlobalID Field
Two options, depending on  [EdgeTag](CellFaceTag_EdgeTag.md 'BoSSS.Foundation.Grid.Classic.CellFaceTag.EdgeTag'):  
- internal edges or periodic boundaries: the global identification of the neighbor cell, i.e. this entry is non-negative.  
- not used for cell face tags that represent boundary conditions: then, this entry should be negative.  
```csharp
public long NeighCell_GlobalID;
```
#### Field Value
[System.Int64](https://docs.microsoft.com/en-us/dotnet/api/System.Int64 'System.Int64')
