#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Grid](BoSSS_Foundation_Grid.md 'BoSSS.Foundation.Grid')
## EdgeMask Class
masks some edges in a [GridData](GridData.md 'BoSSS.Foundation.Grid.Classic.GridData')-object  
```csharp
public class EdgeMask : BoSSS.Foundation.Grid.ExecutionMask
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; [ExecutionMask](ExecutionMask.md 'BoSSS.Foundation.Grid.ExecutionMask') &#129106; EdgeMask  

| Constructors | |
| :--- | :--- |
| [EdgeMask(IGridData, Chunk[])](EdgeMask__ctor_GXU1+HI5tBbnfosvrz5VeA.md 'BoSSS.Foundation.Grid.EdgeMask.EdgeMask(BoSSS.Foundation.Grid.IGridData, BoSSS.Foundation.Grid.Chunk[])') | compiles an edge mask from a set of chunks<br/> |
| [EdgeMask(IGridData, int[], MaskType)](EdgeMask__ctor_kWsALaOov54kxmFohATiRA.md 'BoSSS.Foundation.Grid.EdgeMask.EdgeMask(BoSSS.Foundation.Grid.IGridData, int[], BoSSS.Foundation.Grid.MaskType)') | ctor<br/> |
| [EdgeMask(IGridData, string)](EdgeMask__ctor_A7bazyaUvnqCs37iocmqXQ.md 'BoSSS.Foundation.Grid.EdgeMask.EdgeMask(BoSSS.Foundation.Grid.IGridData, string)') | Creates an edge mask for all edges with an edge tag that<br/>corresponds to the given [edgeTagName](EdgeMask__ctor_A7bazyaUvnqCs37iocmqXQ.md#BoSSS_Foundation_Grid_EdgeMask_EdgeMask(BoSSS_Foundation_Grid_IGridData_string)_edgeTagName 'BoSSS.Foundation.Grid.EdgeMask.EdgeMask(BoSSS.Foundation.Grid.IGridData, string).edgeTagName') |
| [EdgeMask(IGridData, BitArray, MaskType)](EdgeMask__ctor_ZyyGVXleH6Ik+bgT1PWs0g.md 'BoSSS.Foundation.Grid.EdgeMask.EdgeMask(BoSSS.Foundation.Grid.IGridData, System.Collections.BitArray, BoSSS.Foundation.Grid.MaskType)') | ctor<br/> |
| [EdgeMask(IGridData, IEnumerable&lt;Chunk&gt;, MaskType)](EdgeMask__ctor_bx451gZ3l04BJ1nABb126A.md 'BoSSS.Foundation.Grid.EdgeMask.EdgeMask(BoSSS.Foundation.Grid.IGridData, System.Collections.Generic.IEnumerable&lt;BoSSS.Foundation.Grid.Chunk&gt;, BoSSS.Foundation.Grid.MaskType)') | compiles an quadrature execution mask from a set of chunks<br/> |
| [EdgeMask(IGridData, Func&lt;double[],bool&gt;, MaskType)](EdgeMask__ctor_a7YeT2dFrz+i71WuSD1xHQ.md 'BoSSS.Foundation.Grid.EdgeMask.EdgeMask(BoSSS.Foundation.Grid.IGridData, System.Func&lt;double[],bool&gt;, BoSSS.Foundation.Grid.MaskType)') | ctor<br/> |

| Methods | |
| :--- | :--- |
| [Complement()](EdgeMask_Complement().md 'BoSSS.Foundation.Grid.EdgeMask.Complement()') | complimentary edge mask<br/> |
| [CreateInstance(BitArray, MaskType)](EdgeMask_CreateInstance_xrDnz7zPQECS2iNS04_eyQ.md 'BoSSS.Foundation.Grid.EdgeMask.CreateInstance(System.Collections.BitArray, BoSSS.Foundation.Grid.MaskType)') | like ctor;<br/> |
| [GetAdjacentCells()](EdgeMask_GetAdjacentCells().md 'BoSSS.Foundation.Grid.EdgeMask.GetAdjacentCells()') | computes a cell mask that contains all cells with an edge in this edge mask<br/> |
| [GetAdjacentCellsCond(CellMask)](EdgeMask_GetAdjacentCellsCond_NwKaEfWToCcm1wUZmy+AUQ.md 'BoSSS.Foundation.Grid.EdgeMask.GetAdjacentCellsCond(BoSSS.Foundation.Grid.CellMask)') | a cell is in the returned cell mask if<br/>it is a neighbor cell of this edge mask and if it is also neighbor of [X](EdgeMask_GetAdjacentCellsCond_NwKaEfWToCcm1wUZmy+AUQ.md#BoSSS_Foundation_Grid_EdgeMask_GetAdjacentCellsCond(BoSSS_Foundation_Grid_CellMask)_X 'BoSSS.Foundation.Grid.EdgeMask.GetAdjacentCellsCond(BoSSS.Foundation.Grid.CellMask).X') |
| [GetBitMaskForEdgeTag(IGridData, string)](EdgeMask_GetBitMaskForEdgeTag_inLpliAaBrVP1C6Oltclhg.md 'BoSSS.Foundation.Grid.EdgeMask.GetBitMaskForEdgeTag(BoSSS.Foundation.Grid.IGridData, string)') | Constructs the bit mask for all edges with an edge tag that<br/>corresponds to the given [edgeTagName](EdgeMask_GetBitMaskForEdgeTag_inLpliAaBrVP1C6Oltclhg.md#BoSSS_Foundation_Grid_EdgeMask_GetBitMaskForEdgeTag(BoSSS_Foundation_Grid_IGridData_string)_edgeTagName 'BoSSS.Foundation.Grid.EdgeMask.GetBitMaskForEdgeTag(BoSSS.Foundation.Grid.IGridData, string).edgeTagName') |
| [GetEmptyMask(IGridData, MaskType)](EdgeMask_GetEmptyMask_+FqEiKBXMo7m8wN0BJZb4A.md 'BoSSS.Foundation.Grid.EdgeMask.GetEmptyMask(BoSSS.Foundation.Grid.IGridData, BoSSS.Foundation.Grid.MaskType)') | Retrieves an empty edge mask;<br/> |
| [GetFullMask(IGridData, MaskType)](EdgeMask_GetFullMask_ycdP0L_ObfIRIWcW_SwqhQ.md 'BoSSS.Foundation.Grid.EdgeMask.GetFullMask(BoSSS.Foundation.Grid.IGridData, BoSSS.Foundation.Grid.MaskType)') | Retrieves a mask containing all edges (i.e. returns the<br/>complement of [GetEmptyMask(IGridData, MaskType)](EdgeMask_GetEmptyMask_+FqEiKBXMo7m8wN0BJZb4A.md 'BoSSS.Foundation.Grid.EdgeMask.GetEmptyMask(BoSSS.Foundation.Grid.IGridData, BoSSS.Foundation.Grid.MaskType)'))<br/> |
| [GetUpperIndexBound(IGridData)](EdgeMask_GetUpperIndexBound_o0wsgN5Q1gIqiwl9e5xaRA.md 'BoSSS.Foundation.Grid.EdgeMask.GetUpperIndexBound(BoSSS.Foundation.Grid.IGridData)') | see [GetUpperIndexBound(IGridData)](ExecutionMask_GetUpperIndexBound_nxh9MBSaIfIXnuJUDcMq9w.md 'BoSSS.Foundation.Grid.ExecutionMask.GetUpperIndexBound(BoSSS.Foundation.Grid.IGridData)') |
| [SaveToTextFile(string, bool, ItemInfo[])](EdgeMask_SaveToTextFile_yBoqOKXR_MP+z5hj6CAaKg.md 'BoSSS.Foundation.Grid.EdgeMask.SaveToTextFile(string, bool, BoSSS.Foundation.Grid.ExecutionMask.ItemInfo[])') | Writes the mid-points of each edge in this mask to a text file with<br/>the given name. Useful for debugging purposes.<br/> |
| [ToGeometicalMask()](EdgeMask_ToGeometicalMask().md 'BoSSS.Foundation.Grid.EdgeMask.ToGeometicalMask()') | Converts this  <br/>from a logical ([iLogicalEdges](IGridData_iLogicalEdges.md 'BoSSS.Foundation.Grid.IGridData.iLogicalEdges')) mask<br/>to a geometrical ([iGeomEdges](IGridData_iGeomEdges.md 'BoSSS.Foundation.Grid.IGridData.iGeomEdges')) mask.<br/> |
