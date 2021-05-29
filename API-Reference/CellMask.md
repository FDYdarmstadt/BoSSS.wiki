#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Grid](BoSSS_Foundation_Grid.md 'BoSSS.Foundation.Grid')
## CellMask Class
masks some cells in a [GridData](https://docs.microsoft.com/en-us/dotnet/api/GridData 'GridData')-object  
```csharp
public class CellMask : BoSSS.Foundation.Grid.ExecutionMask
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; [ExecutionMask](ExecutionMask.md 'BoSSS.Foundation.Grid.ExecutionMask') &#129106; CellMask  

| Constructors | |
| :--- | :--- |
| [CellMask(IGridData, Chunk, MaskType)](CellMask__ctor_BJFH_tFYgUYZItouALfE2A.md 'BoSSS.Foundation.Grid.CellMask.CellMask(BoSSS.Foundation.Grid.IGridData, BoSSS.Foundation.Grid.Chunk, BoSSS.Foundation.Grid.MaskType)') | compiles a cell mask from a chunk<br/> |
| [CellMask(IGridData, Chunk[], MaskType)](CellMask__ctor_70b2TV5gUIIujznFRa_2+A.md 'BoSSS.Foundation.Grid.CellMask.CellMask(BoSSS.Foundation.Grid.IGridData, BoSSS.Foundation.Grid.Chunk[], BoSSS.Foundation.Grid.MaskType)') | compiles a cell mask from a set of chunks<br/> |
| [CellMask(IGridData, Chunk[])](CellMask__ctor_mfG_nyTg4h_qOV9f8kTrAw.md 'BoSSS.Foundation.Grid.CellMask.CellMask(BoSSS.Foundation.Grid.IGridData, BoSSS.Foundation.Grid.Chunk[])') | compiles a cell mask from a set of chunks<br/> |
| [CellMask(IGridData, int[], MaskType)](CellMask__ctor_pnrUTFBziW68O9vGQORalQ.md 'BoSSS.Foundation.Grid.CellMask.CellMask(BoSSS.Foundation.Grid.IGridData, int[], BoSSS.Foundation.Grid.MaskType)') | ctor<br/> |
| [CellMask(IGridData, BitArray, MaskType)](CellMask__ctor_hzTjXlyr8IhZhJ1pUxEh8Q.md 'BoSSS.Foundation.Grid.CellMask.CellMask(BoSSS.Foundation.Grid.IGridData, System.Collections.BitArray, BoSSS.Foundation.Grid.MaskType)') | ctor<br/> |
| [CellMask(IGridData, IEnumerable&lt;Chunk&gt;, MaskType)](CellMask__ctor_fkiNU1B+ivkboDewDyb7_w.md 'BoSSS.Foundation.Grid.CellMask.CellMask(BoSSS.Foundation.Grid.IGridData, System.Collections.Generic.IEnumerable&lt;BoSSS.Foundation.Grid.Chunk&gt;, BoSSS.Foundation.Grid.MaskType)') | compiles an quadrature execution mask from a set of chunks<br/> |

| Properties | |
| :--- | :--- |
| [NoOfItemsLocally_WithExternal](CellMask_NoOfItemsLocally_WithExternal.md 'BoSSS.Foundation.Grid.CellMask.NoOfItemsLocally_WithExternal') | local number of cells, including external ones<br/> |

| Methods | |
| :--- | :--- |
| [AllEdges()](CellMask_AllEdges().md 'BoSSS.Foundation.Grid.CellMask.AllEdges()') | Returns all connected Edges<br/> |
| [AllNeighbourCells()](CellMask_AllNeighbourCells().md 'BoSSS.Foundation.Grid.CellMask.AllNeighbourCells()') | All cells that share at least an edge with a cell in this mask.<br/> |
| [Complement()](CellMask_Complement().md 'BoSSS.Foundation.Grid.CellMask.Complement()') | complement of this mask (all cells that are NOT in this mask);<br/> |
| [CreateInstance(BitArray, MaskType)](CellMask_CreateInstance_rQ4nvSheQP9OKb2KVjCxvg.md 'BoSSS.Foundation.Grid.CellMask.CreateInstance(System.Collections.BitArray, BoSSS.Foundation.Grid.MaskType)') | like the ctor.<br/> |
| [Equals(object)](CellMask_Equals_Vzsws5+1l_8xwC4XYjVK0g.md 'BoSSS.Foundation.Grid.CellMask.Equals(object)') | %<br/> |
| [GetBitMaskWithExternal()](CellMask_GetBitMaskWithExternal().md 'BoSSS.Foundation.Grid.CellMask.GetBitMaskWithExternal()') | returns a bitmask that contains also information about external/ghost cells.<br/> |
| [GetCellMask(IGridData, Func&lt;Vector,bool&gt;)](CellMask_GetCellMask_TQbACGEMVyv1YGYw7HmdJw.md 'BoSSS.Foundation.Grid.CellMask.GetCellMask(BoSSS.Foundation.Grid.IGridData, System.Func&lt;ilPSP.Vector,bool&gt;)') | Selects all cells according to their cell centers, where [SelectionFunction](CellMask_GetCellMask_TQbACGEMVyv1YGYw7HmdJw.md#BoSSS_Foundation_Grid_CellMask_GetCellMask(BoSSS_Foundation_Grid_IGridData_System_Func_ilPSP_Vector_bool_)_SelectionFunction 'BoSSS.Foundation.Grid.CellMask.GetCellMask(BoSSS.Foundation.Grid.IGridData, System.Func&lt;ilPSP.Vector,bool&gt;).SelectionFunction') is true<br/> |
| [GetEmptyMask(IGridData, MaskType)](CellMask_GetEmptyMask_RLIquY4BdZnXbrL1c63B3A.md 'BoSSS.Foundation.Grid.CellMask.GetEmptyMask(BoSSS.Foundation.Grid.IGridData, BoSSS.Foundation.Grid.MaskType)') | Retrieves an empty cell mask;<br/> |
| [GetEnumerableWithExternal()](CellMask_GetEnumerableWithExternal().md 'BoSSS.Foundation.Grid.CellMask.GetEnumerableWithExternal()') | returns an enumerable structure that also contains external/ghost cells.<br/> |
| [GetFullMask(IGridData, MaskType)](CellMask_GetFullMask_dMpyvY44DsDgTD+BZnwgWw.md 'BoSSS.Foundation.Grid.CellMask.GetFullMask(BoSSS.Foundation.Grid.IGridData, BoSSS.Foundation.Grid.MaskType)') | Retrieves a mask containing all cells (i.e. returns the<br/>complement of [GetEmptyMask(IGridData, MaskType)](CellMask_GetEmptyMask_RLIquY4BdZnXbrL1c63B3A.md 'BoSSS.Foundation.Grid.CellMask.GetEmptyMask(BoSSS.Foundation.Grid.IGridData, BoSSS.Foundation.Grid.MaskType)'))<br/> |
| [GetHashCode()](CellMask_GetHashCode().md 'BoSSS.Foundation.Grid.CellMask.GetHashCode()') | %<br/> |
| [GetUpperIndexBound(IGridData)](CellMask_GetUpperIndexBound_i6wwR+wBSN+lyx88pNAFbg.md 'BoSSS.Foundation.Grid.CellMask.GetUpperIndexBound(BoSSS.Foundation.Grid.IGridData)') | see [GetUpperIndexBound(IGridData)](ExecutionMask_GetUpperIndexBound_nxh9MBSaIfIXnuJUDcMq9w.md 'BoSSS.Foundation.Grid.ExecutionMask.GetUpperIndexBound(BoSSS.Foundation.Grid.IGridData)') |
| [SaveToTextFile(string, bool, ItemInfo[])](CellMask_SaveToTextFile_CEhGBZ6sMnFXwvUFybQNLg.md 'BoSSS.Foundation.Grid.CellMask.SaveToTextFile(string, bool, BoSSS.Foundation.Grid.ExecutionMask.ItemInfo[])') | writes the center coordinates of all cells in this mask to some text file<br/> |
| [ToGeometicalMask()](CellMask_ToGeometicalMask().md 'BoSSS.Foundation.Grid.CellMask.ToGeometicalMask()') | Converts this  <br/>from a logical ([iLogicalCells](IGridData_iLogicalCells.md 'BoSSS.Foundation.Grid.IGridData.iLogicalCells')) mask<br/>to a geometrical ([iGeomCells](IGridData_iGeomCells.md 'BoSSS.Foundation.Grid.IGridData.iGeomCells')) mask.<br/> |
| [ToLogicalMask()](CellMask_ToLogicalMask().md 'BoSSS.Foundation.Grid.CellMask.ToLogicalMask()') | Converts this  <br/>from a geometrical ([iGeomCells](IGridData_iGeomCells.md 'BoSSS.Foundation.Grid.IGridData.iGeomCells')) mask<br/>to a  logical ([iLogicalCells](IGridData_iLogicalCells.md 'BoSSS.Foundation.Grid.IGridData.iLogicalCells')) mask.<br/> |
