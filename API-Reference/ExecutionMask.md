#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Grid](BoSSS_Foundation_Grid.md 'BoSSS.Foundation.Grid')
## ExecutionMask Class
The grid mask is one core part of the subgrid framework;  
The [SubGrid](SubGrid.md 'BoSSS.Foundation.Grid.SubGrid')-object uses  
cell masks (see [CellMask](CellMask.md 'BoSSS.Foundation.Grid.CellMask'))  
and edge masks (see [EdgeMask](EdgeMask.md 'BoSSS.Foundation.Grid.EdgeMask'))  
to memorize which parts of the whole grid   
belong to the subgrid.  
```csharp
public abstract class ExecutionMask :
System.Collections.Generic.IEnumerable<BoSSS.Foundation.Grid.Chunk>,
System.Collections.IEnumerable
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; ExecutionMask  

Derived  
&#8627; [CellMask](CellMask.md 'BoSSS.Foundation.Grid.CellMask')  
&#8627; [EdgeMask](EdgeMask.md 'BoSSS.Foundation.Grid.EdgeMask')  

Implements [System.Collections.Generic.IEnumerable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')[Chunk](Chunk.md 'BoSSS.Foundation.Grid.Chunk')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1'), [System.Collections.IEnumerable](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.IEnumerable 'System.Collections.IEnumerable')  

| Constructors | |
| :--- | :--- |
| [ExecutionMask(IGridData, int[], MaskType)](ExecutionMask__ctor_JZ21jkeHkncUcob8dcsJlA.md 'BoSSS.Foundation.Grid.ExecutionMask.ExecutionMask(BoSSS.Foundation.Grid.IGridData, int[], BoSSS.Foundation.Grid.MaskType)') | For those users who know what they are doing, here <br/>a fast version without any 'compilation'; The parameters are not<br/>checked;<br/> |
| [ExecutionMask(IGridData, BitArray, MaskType)](ExecutionMask__ctor_Dho41D3bI_QqKgZcxzjfeA.md 'BoSSS.Foundation.Grid.ExecutionMask.ExecutionMask(BoSSS.Foundation.Grid.IGridData, System.Collections.BitArray, BoSSS.Foundation.Grid.MaskType)') | Builds an execution mask from a bit array. If an entry is set to<br/>true in the bit array, it indicates that an element should be part<br/>of the execution mask.<br/> |
| [ExecutionMask(IGridData, IEnumerable&lt;int&gt;, MaskType)](ExecutionMask__ctor_n_YpDZ1v3p65k6XED20hkQ.md 'BoSSS.Foundation.Grid.ExecutionMask.ExecutionMask(BoSSS.Foundation.Grid.IGridData, System.Collections.Generic.IEnumerable&lt;int&gt;, BoSSS.Foundation.Grid.MaskType)') | Compiles an quadrature execution mask from a set of indices<br/> |

| Fields | |
| :--- | :--- |
| [m_BitMask](ExecutionMask_m_BitMask.md 'BoSSS.Foundation.Grid.ExecutionMask.m_BitMask') | Cache for the bit mask corresponding to the mask defined by the<br/>sequence in [Sequence](ExecutionMask_Sequence.md 'BoSSS.Foundation.Grid.ExecutionMask.Sequence') |
| [m_IMax](ExecutionMask_m_IMax.md 'BoSSS.Foundation.Grid.ExecutionMask.m_IMax') | [IMax](ExecutionMask_IMax.md 'BoSSS.Foundation.Grid.ExecutionMask.IMax') |
| [Sequence](ExecutionMask_Sequence.md 'BoSSS.Foundation.Grid.ExecutionMask.Sequence') | Main storage entity of this class. Encoding: <br/> |

| Properties | |
| :--- | :--- |
| [GridData](ExecutionMask_GridData.md 'BoSSS.Foundation.Grid.ExecutionMask.GridData') | the grid that this mask is associated with (necessary for methods like [Complement&lt;T&gt;()](ExecutionMask_Complement_T_().md 'BoSSS.Foundation.Grid.ExecutionMask.Complement&lt;T&gt;()'), ...)<br/> |
| [IMax](ExecutionMask_IMax.md 'BoSSS.Foundation.Grid.ExecutionMask.IMax') | The highest used element (cell or edge) index in this execution<br/>mask; For an empty mask, it is -1;<br/> |
| [IsEmptyOnRank](ExecutionMask_IsEmptyOnRank.md 'BoSSS.Foundation.Grid.ExecutionMask.IsEmptyOnRank') | true if this mask contains no items on he current MPI process<br/> |
| [ItemEnum](ExecutionMask_ItemEnum.md 'BoSSS.Foundation.Grid.ExecutionMask.ItemEnum') | An enumerable which contains all items/indices in this mask;<br/> |
| [MaskType](ExecutionMask_MaskType.md 'BoSSS.Foundation.Grid.ExecutionMask.MaskType') | Whether this mask refers to logical entities (e.g. aggregation cells) or <br/>geometrical entities (i.e. the parts of an aggregate cell).<br/> |
| [NoOfItemsLocally](ExecutionMask_NoOfItemsLocally.md 'BoSSS.Foundation.Grid.ExecutionMask.NoOfItemsLocally') | number of mask items (cells or edges), locally on this MPI process<br/> |

| Methods | |
| :--- | :--- |
| [CompIMax()](ExecutionMask_CompIMax().md 'BoSSS.Foundation.Grid.ExecutionMask.CompIMax()') | Computes [IMax](ExecutionMask_IMax.md 'BoSSS.Foundation.Grid.ExecutionMask.IMax') |
| [Complement&lt;T&gt;()](ExecutionMask_Complement_T_().md 'BoSSS.Foundation.Grid.ExecutionMask.Complement&lt;T&gt;()') | Complement of this execution mask (all elements that are not in this mask);<br/> |
| [Complement&lt;T&gt;(T)](ExecutionMask_Complement_Vy5+_sJINbe9sJQxDH8_6w.md 'BoSSS.Foundation.Grid.ExecutionMask.Complement&lt;T&gt;(T)') | static version of [Complement&lt;T&gt;()](ExecutionMask_Complement_T_().md 'BoSSS.Foundation.Grid.ExecutionMask.Complement&lt;T&gt;()') |
| [Contains(int)](ExecutionMask_Contains_GRoUa_Ff5FVhCm62q9m1Ng.md 'BoSSS.Foundation.Grid.ExecutionMask.Contains(int)') | Checks whether the given [element](ExecutionMask_Contains_GRoUa_Ff5FVhCm62q9m1Ng.md#BoSSS_Foundation_Grid_ExecutionMask_Contains(int)_element 'BoSSS.Foundation.Grid.ExecutionMask.Contains(int).element') is contained<br/>in this mask<br/> |
| [CreateInstance(BitArray, MaskType)](ExecutionMask_CreateInstance_TodRsoZKXJpU189eUneXZQ.md 'BoSSS.Foundation.Grid.ExecutionMask.CreateInstance(System.Collections.BitArray, BoSSS.Foundation.Grid.MaskType)') | similar to constructor<br/> |
| [Equals(object)](ExecutionMask_Equals_PvMqCrLi0JhOq2LDQTtCwg.md 'BoSSS.Foundation.Grid.ExecutionMask.Equals(object)') | Compares two masks according to the masked<br/>elements<br/> |
| [Except&lt;T&gt;(T)](ExecutionMask_Except_LF_xfpL3ejs+dky0mDO97Q.md 'BoSSS.Foundation.Grid.ExecutionMask.Except&lt;T&gt;(T)') | Creates an execution mask which only contains elements that are<br/>included in this mask but not in [otherMask](ExecutionMask_Except_LF_xfpL3ejs+dky0mDO97Q.md#BoSSS_Foundation_Grid_ExecutionMask_Except_T_(T)_otherMask 'BoSSS.Foundation.Grid.ExecutionMask.Except&lt;T&gt;(T).otherMask'),<br/> |
| [FromChunkEnum(IEnumerable&lt;Chunk&gt;)](ExecutionMask_FromChunkEnum_8ZQBr2Vds4HR+jcM5h7Oyw.md 'BoSSS.Foundation.Grid.ExecutionMask.FromChunkEnum(System.Collections.Generic.IEnumerable&lt;BoSSS.Foundation.Grid.Chunk&gt;)') | Transforms a list of chunks into a sequence.<br/> |
| [FromIndEnum(IEnumerable&lt;int&gt;)](ExecutionMask_FromIndEnum_GheZosnRAAsPuf4wZsR1bg.md 'BoSSS.Foundation.Grid.ExecutionMask.FromIndEnum(System.Collections.Generic.IEnumerable&lt;int&gt;)') | Constructs the [System.Collections.BitArray](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.BitArray 'System.Collections.BitArray') representation of the given<br/>list of indices<br/> |
| [GetBitMask()](ExecutionMask_GetBitMask().md 'BoSSS.Foundation.Grid.ExecutionMask.GetBitMask()') | returns a bitmask which marks the same items as this object<br/> |
| [GetEnumerator()](ExecutionMask_GetEnumerator().md 'BoSSS.Foundation.Grid.ExecutionMask.GetEnumerator()') | Chunk-wise enumeration<br/> |
| [GetHashCode()](ExecutionMask_GetHashCode().md 'BoSSS.Foundation.Grid.ExecutionMask.GetHashCode()') | [System.Object.GetHashCode](https://docs.microsoft.com/en-us/dotnet/api/System.Object.GetHashCode 'System.Object.GetHashCode') |
| [GetIndex2MaskItemMap()](ExecutionMask_GetIndex2MaskItemMap().md 'BoSSS.Foundation.Grid.ExecutionMask.GetIndex2MaskItemMap()') | Returns an array which maps indices of cells or edges to indices into this masks items.<br/> |
| [GetItemEnumerator()](ExecutionMask_GetItemEnumerator().md 'BoSSS.Foundation.Grid.ExecutionMask.GetItemEnumerator()') | An enumerator which contains all items/indices in this mask;<br/> |
| [GetSummary()](ExecutionMask_GetSummary().md 'BoSSS.Foundation.Grid.ExecutionMask.GetSummary()') | Used for displaying a summary of this mask in the debugger<br/> |
| [GetUpperIndexBound(IGridData)](ExecutionMask_GetUpperIndexBound_nxh9MBSaIfIXnuJUDcMq9w.md 'BoSSS.Foundation.Grid.ExecutionMask.GetUpperIndexBound(BoSSS.Foundation.Grid.IGridData)') | Retrieves the upper limit of the index range, depending on the type of mask:<br/>- [NoOfLocalUpdatedCells](ILogicalCellData_NoOfLocalUpdatedCells.md 'BoSSS.Foundation.Grid.ILogicalCellData.NoOfLocalUpdatedCells'), for logical cell mask ([CellMask](CellMask.md 'BoSSS.Foundation.Grid.CellMask'), [Logical](MaskType.md#BoSSS_Foundation_Grid_MaskType_Logical 'BoSSS.Foundation.Grid.MaskType.Logical'))<br/>- [Count](IGeometricalCellsData_Count.md 'BoSSS.Foundation.Grid.IGeometricalCellsData.Count'), for geometrical cell mask ([CellMask](CellMask.md 'BoSSS.Foundation.Grid.CellMask'), [Geometrical](MaskType.md#BoSSS_Foundation_Grid_MaskType_Geometrical 'BoSSS.Foundation.Grid.MaskType.Geometrical'))<br/>- [Count](ILogicalEdgeData_Count.md 'BoSSS.Foundation.Grid.ILogicalEdgeData.Count'), for logical edge mask ([EdgeMask](EdgeMask.md 'BoSSS.Foundation.Grid.EdgeMask'), [Logical](MaskType.md#BoSSS_Foundation_Grid_MaskType_Logical 'BoSSS.Foundation.Grid.MaskType.Logical'))<br/>- [Count](IGeometricalEdgeData_Count.md 'BoSSS.Foundation.Grid.IGeometricalEdgeData.Count'), for geometrical edge mask ([EdgeMask](EdgeMask.md 'BoSSS.Foundation.Grid.EdgeMask'), [Geometrical](MaskType.md#BoSSS_Foundation_Grid_MaskType_Geometrical 'BoSSS.Foundation.Grid.MaskType.Geometrical'))<br/> |
| [Intersect&lt;T&gt;(T, T)](ExecutionMask_Intersect_4Yd9PFlrcgx7hmxZVkN2yQ.md 'BoSSS.Foundation.Grid.ExecutionMask.Intersect&lt;T&gt;(T, T)') | Creates an execution mask that is the intersection of two masks;<br/> |
| [Intersect&lt;T&gt;(T)](ExecutionMask_Intersect_G2Crj773T_ubfOhvVTgZXw.md 'BoSSS.Foundation.Grid.ExecutionMask.Intersect&lt;T&gt;(T)') | Creates an execution mask which only contains elements that are<br/>included in this mask and in the given mask<br/>[otherMask](ExecutionMask_Intersect_G2Crj773T_ubfOhvVTgZXw.md#BoSSS_Foundation_Grid_ExecutionMask_Intersect_T_(T)_otherMask 'BoSSS.Foundation.Grid.ExecutionMask.Intersect&lt;T&gt;(T).otherMask').<br/> |
| [IsSubMaskOf(ExecutionMask)](ExecutionMask_IsSubMaskOf_TpPxNSox_GV7XNvkaA88ZA.md 'BoSSS.Foundation.Grid.ExecutionMask.IsSubMaskOf(BoSSS.Foundation.Grid.ExecutionMask)') | true if this mask is a subset of [o](ExecutionMask_IsSubMaskOf_TpPxNSox_GV7XNvkaA88ZA.md#BoSSS_Foundation_Grid_ExecutionMask_IsSubMaskOf(BoSSS_Foundation_Grid_ExecutionMask)_o 'BoSSS.Foundation.Grid.ExecutionMask.IsSubMaskOf(BoSSS.Foundation.Grid.ExecutionMask).o') |
| [PushChunk(List&lt;int&gt;, Chunk)](ExecutionMask_PushChunk_2byd_qd3jEg+tR8Hs2MlxA.md 'BoSSS.Foundation.Grid.ExecutionMask.PushChunk(System.Collections.Generic.List&lt;int&gt;, BoSSS.Foundation.Grid.Chunk)') | Pushes chunk [c](ExecutionMask_PushChunk_2byd_qd3jEg+tR8Hs2MlxA.md#BoSSS_Foundation_Grid_ExecutionMask_PushChunk(System_Collections_Generic_List_int__BoSSS_Foundation_Grid_Chunk)_c 'BoSSS.Foundation.Grid.ExecutionMask.PushChunk(System.Collections.Generic.List&lt;int&gt;, BoSSS.Foundation.Grid.Chunk).c') onto [seq](ExecutionMask_PushChunk_2byd_qd3jEg+tR8Hs2MlxA.md#BoSSS_Foundation_Grid_ExecutionMask_PushChunk(System_Collections_Generic_List_int__BoSSS_Foundation_Grid_Chunk)_seq 'BoSSS.Foundation.Grid.ExecutionMask.PushChunk(System.Collections.Generic.List&lt;int&gt;, BoSSS.Foundation.Grid.Chunk).seq') by<br/>encoding it according to the entries of [Sequence](ExecutionMask_Sequence.md 'BoSSS.Foundation.Grid.ExecutionMask.Sequence') |
| [SaveToTextFile(string, bool, ItemInfo[])](ExecutionMask_SaveToTextFile_zxcrmjfSy_QRbbxFBybYKw.md 'BoSSS.Foundation.Grid.ExecutionMask.SaveToTextFile(string, bool, BoSSS.Foundation.Grid.ExecutionMask.ItemInfo[])') | Serializes all elements of this mask (identified by global/physical coordinates) to a CSV format and saves the<br/>result in a file with the given [fileName](ExecutionMask_SaveToTextFile_zxcrmjfSy_QRbbxFBybYKw.md#BoSSS_Foundation_Grid_ExecutionMask_SaveToTextFile(string_bool_BoSSS_Foundation_Grid_ExecutionMask_ItemInfo__)_fileName 'BoSSS.Foundation.Grid.ExecutionMask.SaveToTextFile(string, bool, BoSSS.Foundation.Grid.ExecutionMask.ItemInfo[]).fileName').<br/> |
| [Union&lt;T&gt;(T, T)](ExecutionMask_Union_7uTSX2IQLuCN71TAsb8EaA.md 'BoSSS.Foundation.Grid.ExecutionMask.Union&lt;T&gt;(T, T)') | Creates an execution mask that is the union of two masks;<br/> |
| [Union&lt;T&gt;(T)](ExecutionMask_Union_R4PSuKvZeHZBREJZajCvfw.md 'BoSSS.Foundation.Grid.ExecutionMask.Union&lt;T&gt;(T)') | Creates an execution mask which only contains elements that are<br/>included in this mask OR in the given mask<br/>[otherMask](ExecutionMask_Union_R4PSuKvZeHZBREJZajCvfw.md#BoSSS_Foundation_Grid_ExecutionMask_Union_T_(T)_otherMask 'BoSSS.Foundation.Grid.ExecutionMask.Union&lt;T&gt;(T).otherMask').<br/> |

| Explicit Interface Implementations | |
| :--- | :--- |
| [System.Collections.IEnumerable.GetEnumerator()](ExecutionMask_System_Collections_IEnumerable_GetEnumerator().md 'BoSSS.Foundation.Grid.ExecutionMask.System.Collections.IEnumerable.GetEnumerator()') | Chunk-wise enumeration<br/> |
