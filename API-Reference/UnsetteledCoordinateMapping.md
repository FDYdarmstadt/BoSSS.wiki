#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation](BoSSS_Foundation.md 'BoSSS.Foundation')
## UnsetteledCoordinateMapping Class
This class provides bijective mappings:  
<list type="bullet">
  <item>
               First, between <em>local field coordinate indices</em> and <em>local unique indices</em>,
               by the methods <see cref="M:BoSSS.Foundation.UnsetteledCoordinateMapping.LocalUniqueCoordinateIndex(System.Int32,System.Int32,System.Int32)" /> and <see cref="M:BoSSS.Foundation.UnsetteledCoordinateMapping.LocalFieldCoordinateIndex(System.Int32,System.Int32@,System.Int32@,System.Int32@)" />, 
               and ...
              </item>
  <item>
               second, between <em>local unique indices</em> and <em>global unique indices</em>,
               by the methods <see cref="M:BoSSS.Foundation.UnsetteledCoordinateMapping.Global2LocalIndex(System.Int64)" /> and <see cref="M:BoSSS.Foundation.UnsetteledCoordinateMapping.Local2GlobalIndex(System.Int32)" />.
              </item>
</list>  
In easy words, that means it maps the DG coordinate from a list of fields into one long, one-dimensional vector  
and it converts between indices that are valid only on the actual MPI process (local indices)  
and indices that are valid among all MPI processes in the current MPI communicator (global indices).  
```csharp
public class UnsetteledCoordinateMapping : ilPSP.Partitioning,
ilPSP.IBlockPartitioning,
ilPSP.IPartitioning
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; [ilPSP.Partitioning](https://docs.microsoft.com/en-us/dotnet/api/ilPSP.Partitioning 'ilPSP.Partitioning') &#129106; UnsetteledCoordinateMapping  

Derived  
&#8627; [CoordinateMapping](CoordinateMapping.md 'BoSSS.Foundation.CoordinateMapping')  

Implements [ilPSP.IBlockPartitioning](https://docs.microsoft.com/en-us/dotnet/api/ilPSP.IBlockPartitioning 'ilPSP.IBlockPartitioning'), [ilPSP.IPartitioning](https://docs.microsoft.com/en-us/dotnet/api/ilPSP.IPartitioning 'ilPSP.IPartitioning')  
### Remarks
A "<em>local index</em>" is an index that is valid only on the actual MPI process,  
while a "<em>global index</em>" is an index that is valid among all MPI processes   
(in the corresponding MPI communicator).<br />  
A "<em>local field coordinate index</em>" is a tuple (<i>f</i>,<i>j</i>,<i>n</i>), where...<br /><list type="bullet">
  <item>
    <i>f</i> is a <see cref="T:BoSSS.Foundation.DGField" />,</item>
  <item>
    <i>j</i> is a local cell index and </item>
  <item>
    <i>n</i> is a polynomial index;</item>
</list>  
A "<em>local unique index</em>" is a single integer that is unique for every field in this mapping,   
for every local cell and for every polynomial;  
<br />  
In this class, the DG fields are not specified. Hence, only a list of  
[Basis](Basis.md 'BoSSS.Foundation.Basis')-objects is provided ([BasisS](UnsetteledCoordinateMapping_BasisS.md 'BoSSS.Foundation.UnsetteledCoordinateMapping.BasisS')) to do the index computation.  
Any list of fields with equal DG basis can be accessed;  
If the mapping should be limited to a specific list of DG fields, the [CoordinateMapping](CoordinateMapping.md 'BoSSS.Foundation.CoordinateMapping')  
class can be used.  

| Constructors | |
| :--- | :--- |
| [UnsetteledCoordinateMapping(Basis[])](UnsetteledCoordinateMapping__ctor_qnTaar5Jamipl_ZaaGjeWA.md 'BoSSS.Foundation.UnsetteledCoordinateMapping.UnsetteledCoordinateMapping(BoSSS.Foundation.Basis[])') | Constructs a new mapping from an ordered list of basis functions;<br/> |
| [UnsetteledCoordinateMapping(IGridData, IEnumerable&lt;Basis&gt;, MPI_Comm)](UnsetteledCoordinateMapping__ctor_b1P2r9kB1ZGupjWBjoKdRw.md 'BoSSS.Foundation.UnsetteledCoordinateMapping.UnsetteledCoordinateMapping(BoSSS.Foundation.Grid.IGridData, System.Collections.Generic.IEnumerable&lt;BoSSS.Foundation.Basis&gt;, MPI.Wrappers.MPI_Comm)') | Constructs a new mapping from an ordered list of basis functions;<br/> |
| [UnsetteledCoordinateMapping(IGridData)](UnsetteledCoordinateMapping__ctor_5tcE4fdWuwfmRePEg4EZaQ.md 'BoSSS.Foundation.UnsetteledCoordinateMapping.UnsetteledCoordinateMapping(BoSSS.Foundation.Grid.IGridData)') | Constructs an empty mapping.<br/> |
| [UnsetteledCoordinateMapping(IEnumerable&lt;Basis&gt;)](UnsetteledCoordinateMapping__ctor_c08lXz7sNlD4n14POdQINA.md 'BoSSS.Foundation.UnsetteledCoordinateMapping.UnsetteledCoordinateMapping(System.Collections.Generic.IEnumerable&lt;BoSSS.Foundation.Basis&gt;)') | Constructs a new mapping from an ordered list of basis functions;<br/> |

| Fields | |
| :--- | :--- |
| [m_BasisS](UnsetteledCoordinateMapping_m_BasisS.md 'BoSSS.Foundation.UnsetteledCoordinateMapping.m_BasisS') | [BasisS](UnsetteledCoordinateMapping_BasisS.md 'BoSSS.Foundation.UnsetteledCoordinateMapping.BasisS');<br/>             |
| [m_Context](UnsetteledCoordinateMapping_m_Context.md 'BoSSS.Foundation.UnsetteledCoordinateMapping.m_Context') | DG context<br/> |
| [m_j0CoordinateIndex](UnsetteledCoordinateMapping_m_j0CoordinateIndex.md 'BoSSS.Foundation.UnsetteledCoordinateMapping.m_j0CoordinateIndex') | local unique index of the 0th coordinate in the 0th cell for each field;<br/>index: field or basis index;<br/> |
| [m_MaxTotalNoOfCoordinatesPerCell](UnsetteledCoordinateMapping_m_MaxTotalNoOfCoordinatesPerCell.md 'BoSSS.Foundation.UnsetteledCoordinateMapping.m_MaxTotalNoOfCoordinatesPerCell') | the total number of coordinates of all fields in this mapping in one cell.<br/> |
| [m_MinTotalNoOfCoordinatesPerCell](UnsetteledCoordinateMapping_m_MinTotalNoOfCoordinatesPerCell.md 'BoSSS.Foundation.UnsetteledCoordinateMapping.m_MinTotalNoOfCoordinatesPerCell') | the minimum number of coordinates of all fields in this mapping in one cell.<br/> |

| Properties | |
| :--- | :--- |
| [AllBlockSizesEqual](UnsetteledCoordinateMapping_AllBlockSizesEqual.md 'BoSSS.Foundation.UnsetteledCoordinateMapping.AllBlockSizesEqual') | Always true-frame blocks are used here.<br/> |
| [BasisS](UnsetteledCoordinateMapping_BasisS.md 'BoSSS.Foundation.UnsetteledCoordinateMapping.BasisS') | the basis object of all field in this mapping;<br/> |
| [CellDepLength](UnsetteledCoordinateMapping_CellDepLength.md 'BoSSS.Foundation.UnsetteledCoordinateMapping.CellDepLength') | True, if the degrees of freedom are cell-dependent.<br/>This depends on the used DG basis (see [BasisS](UnsetteledCoordinateMapping_BasisS.md 'BoSSS.Foundation.UnsetteledCoordinateMapping.BasisS'));<br/> |
| [FirstBlock](UnsetteledCoordinateMapping_FirstBlock.md 'BoSSS.Foundation.UnsetteledCoordinateMapping.FirstBlock') | [ilPSP.IBlockPartitioning.FirstBlock](https://docs.microsoft.com/en-us/dotnet/api/ilPSP.IBlockPartitioning.FirstBlock 'ilPSP.IBlockPartitioning.FirstBlock') |
| [GlobalCount](UnsetteledCoordinateMapping_GlobalCount.md 'BoSSS.Foundation.UnsetteledCoordinateMapping.GlobalCount') | total number of coordinates in all processors<br/> |
| [GridDat](UnsetteledCoordinateMapping_GridDat.md 'BoSSS.Foundation.UnsetteledCoordinateMapping.GridDat') | The grid on which this mapping relies on.<br/> |
| [IsMutable](UnsetteledCoordinateMapping_IsMutable.md 'BoSSS.Foundation.UnsetteledCoordinateMapping.IsMutable') | maybe, it depends...<br/> |
| [LocalNoOfBlocks](UnsetteledCoordinateMapping_LocalNoOfBlocks.md 'BoSSS.Foundation.UnsetteledCoordinateMapping.LocalNoOfBlocks') | Equal to local number of cells, i.e. each cell corresponds to one block, see also<br/>[ilPSP.IBlockPartitioning.TotalNoOfBlocks](https://docs.microsoft.com/en-us/dotnet/api/ilPSP.IBlockPartitioning.TotalNoOfBlocks 'ilPSP.IBlockPartitioning.TotalNoOfBlocks').<br/> |
| [MaxTotalNoOfCoordinatesPerCell](UnsetteledCoordinateMapping_MaxTotalNoOfCoordinatesPerCell.md 'BoSSS.Foundation.UnsetteledCoordinateMapping.MaxTotalNoOfCoordinatesPerCell') | the total number of coordinates of all fields in this mapping in one cell.<br/> |
| [MinTotalNoOfCoordinatesPerCell](UnsetteledCoordinateMapping_MinTotalNoOfCoordinatesPerCell.md 'BoSSS.Foundation.UnsetteledCoordinateMapping.MinTotalNoOfCoordinatesPerCell') | the total number of coordinates of all fields in this mapping in one cell.<br/> |
| [NExternal](UnsetteledCoordinateMapping_NExternal.md 'BoSSS.Foundation.UnsetteledCoordinateMapping.NExternal') | number of external, or ghost coordinates (DG coordinates in external (aka. ghost) cells);<br/> |
| [NoOfCoordinatesPerCell](UnsetteledCoordinateMapping_NoOfCoordinatesPerCell.md 'BoSSS.Foundation.UnsetteledCoordinateMapping.NoOfCoordinatesPerCell') | Number of DG coordinates  of all fields in this mapping in one cell.<br/> |
| [NoOfVariables](UnsetteledCoordinateMapping_NoOfVariables.md 'BoSSS.Foundation.UnsetteledCoordinateMapping.NoOfVariables') | Number of elements in [BasisS](UnsetteledCoordinateMapping_BasisS.md 'BoSSS.Foundation.UnsetteledCoordinateMapping.BasisS'), i.e. number of dependent variables resp. scalar fields.<br/> |
| [Ntotal](UnsetteledCoordinateMapping_Ntotal.md 'BoSSS.Foundation.UnsetteledCoordinateMapping.Ntotal') | total number of locally stored coordinates<br/>(internal, border and external elements);<br/> |
| [TotalNoOfBlocks](UnsetteledCoordinateMapping_TotalNoOfBlocks.md 'BoSSS.Foundation.UnsetteledCoordinateMapping.TotalNoOfBlocks') | Equal to total number of cells, i.e. each cell corresponds to one block, see also<br/>[ilPSP.IBlockPartitioning.TotalNoOfBlocks](https://docs.microsoft.com/en-us/dotnet/api/ilPSP.IBlockPartitioning.TotalNoOfBlocks 'ilPSP.IBlockPartitioning.TotalNoOfBlocks').<br/> |

| Methods | |
| :--- | :--- |
| [Equals(object)](UnsetteledCoordinateMapping_Equals_RS_tE39KtNGQEXvygYekxw.md 'BoSSS.Foundation.UnsetteledCoordinateMapping.Equals(object)') | two [UnsetteledCoordinateMapping](UnsetteledCoordinateMapping.md 'BoSSS.Foundation.UnsetteledCoordinateMapping'), if their [BasisS](UnsetteledCoordinateMapping_BasisS.md 'BoSSS.Foundation.UnsetteledCoordinateMapping.BasisS')-properties<br/>are equal (for every entry);<br/> |
| [EqualsUnsetteled(UnsetteledCoordinateMapping)](UnsetteledCoordinateMapping_EqualsUnsetteled_ey5FgICh7RG0fNOCSspUXQ.md 'BoSSS.Foundation.UnsetteledCoordinateMapping.EqualsUnsetteled(BoSSS.Foundation.UnsetteledCoordinateMapping)') | two [UnsetteledCoordinateMapping](UnsetteledCoordinateMapping.md 'BoSSS.Foundation.UnsetteledCoordinateMapping'), if their [BasisS](UnsetteledCoordinateMapping_BasisS.md 'BoSSS.Foundation.UnsetteledCoordinateMapping.BasisS')-properties<br/>are equal (for every entry);<br/> |
| [FindProcessForBlock(long)](UnsetteledCoordinateMapping_FindProcessForBlock_ywTL3r8hcnFO2pqO_oBShg.md 'BoSSS.Foundation.UnsetteledCoordinateMapping.FindProcessForBlock(long)') | [ilPSP.IBlockPartitioning.FindProcessForBlock(System.Int64)](https://docs.microsoft.com/en-us/dotnet/api/ilPSP.IBlockPartitioning.FindProcessForBlock#ilPSP_IBlockPartitioning_FindProcessForBlock_System_Int64_ 'ilPSP.IBlockPartitioning.FindProcessForBlock(System.Int64)') |
| [GetBlockI0(long)](UnsetteledCoordinateMapping_GetBlockI0_WhlsoUdKz6Q+FrAgc50NJg.md 'BoSSS.Foundation.UnsetteledCoordinateMapping.GetBlockI0(long)') | [ilPSP.IBlockPartitioning.GetBlockI0(System.Int64)](https://docs.microsoft.com/en-us/dotnet/api/ilPSP.IBlockPartitioning.GetBlockI0#ilPSP_IBlockPartitioning_GetBlockI0_System_Int64_ 'ilPSP.IBlockPartitioning.GetBlockI0(System.Int64)') |
| [GetBlockIndex(long)](UnsetteledCoordinateMapping_GetBlockIndex_OWpVqssmEWfNDZ6BtXDpcg.md 'BoSSS.Foundation.UnsetteledCoordinateMapping.GetBlockIndex(long)') | [ilPSP.IBlockPartitioning.GetBlockIndex(System.Int64)](https://docs.microsoft.com/en-us/dotnet/api/ilPSP.IBlockPartitioning.GetBlockIndex#ilPSP_IBlockPartitioning_GetBlockIndex_System_Int64_ 'ilPSP.IBlockPartitioning.GetBlockIndex(System.Int64)') |
| [GetBlockLen(long)](UnsetteledCoordinateMapping_GetBlockLen_TJ616XH9FMmZASfkHGHRGw.md 'BoSSS.Foundation.UnsetteledCoordinateMapping.GetBlockLen(long)') | [ilPSP.IBlockPartitioning.GetBlockLen(System.Int64)](https://docs.microsoft.com/en-us/dotnet/api/ilPSP.IBlockPartitioning.GetBlockLen#ilPSP_IBlockPartitioning_GetBlockLen_System_Int64_ 'ilPSP.IBlockPartitioning.GetBlockLen(System.Int64)') |
| [GetBlockType(long)](UnsetteledCoordinateMapping_GetBlockType_RUNK7AUZw7EY4BJi7JVWQw.md 'BoSSS.Foundation.UnsetteledCoordinateMapping.GetBlockType(long)') | [ilPSP.IBlockPartitioning.GetBlockType(System.Int64)](https://docs.microsoft.com/en-us/dotnet/api/ilPSP.IBlockPartitioning.GetBlockType#ilPSP_IBlockPartitioning_GetBlockType_System_Int64_ 'ilPSP.IBlockPartitioning.GetBlockType(System.Int64)') |
| [GetFirstBlock(int)](UnsetteledCoordinateMapping_GetFirstBlock_r9Wih8M8QVuboZVD2O0q5Q.md 'BoSSS.Foundation.UnsetteledCoordinateMapping.GetFirstBlock(int)') | [ilPSP.IBlockPartitioning.GetFirstBlock(System.Int32)](https://docs.microsoft.com/en-us/dotnet/api/ilPSP.IBlockPartitioning.GetFirstBlock#ilPSP_IBlockPartitioning_GetFirstBlock_System_Int32_ 'ilPSP.IBlockPartitioning.GetFirstBlock(System.Int32)') |
| [GetHashCode()](UnsetteledCoordinateMapping_GetHashCode().md 'BoSSS.Foundation.UnsetteledCoordinateMapping.GetHashCode()') | calls base implementation<br/> |
| [GetImmutableBlockPartitioning()](UnsetteledCoordinateMapping_GetImmutableBlockPartitioning().md 'BoSSS.Foundation.UnsetteledCoordinateMapping.GetImmutableBlockPartitioning()') | [ilPSP.IBlockPartitioning.GetImmutableBlockPartitioning](https://docs.microsoft.com/en-us/dotnet/api/ilPSP.IBlockPartitioning.GetImmutableBlockPartitioning 'ilPSP.IBlockPartitioning.GetImmutableBlockPartitioning') |
| [GetLocalNoOfBlocks(int)](UnsetteledCoordinateMapping_GetLocalNoOfBlocks_T4Be1DlBqd32jT4LXMkx7w.md 'BoSSS.Foundation.UnsetteledCoordinateMapping.GetLocalNoOfBlocks(int)') | [ilPSP.IBlockPartitioning.GetLocalNoOfBlocks(System.Int32)](https://docs.microsoft.com/en-us/dotnet/api/ilPSP.IBlockPartitioning.GetLocalNoOfBlocks#ilPSP_IBlockPartitioning_GetLocalNoOfBlocks_System_Int32_ 'ilPSP.IBlockPartitioning.GetLocalNoOfBlocks(System.Int32)') |
| [GetLocalNoOfDOFs()](UnsetteledCoordinateMapping_GetLocalNoOfDOFs().md 'BoSSS.Foundation.UnsetteledCoordinateMapping.GetLocalNoOfDOFs()') | Local (on this MPI process) number of degrees-of-freedom; <br/>this can be different than [ilPSP.Partitioning.LocalLength](https://docs.microsoft.com/en-us/dotnet/api/ilPSP.Partitioning.LocalLength 'ilPSP.Partitioning.LocalLength'), e.g. in the XDG case.<br/> |
| [GetSubvectorIndices(bool, int[])](UnsetteledCoordinateMapping_GetSubvectorIndices_1f4_x9oYMYvGPlONTk_mBw.md 'BoSSS.Foundation.UnsetteledCoordinateMapping.GetSubvectorIndices(bool, int[])') | Returns global unique indices which correlate to a certain sub-set of this mappings's basises ([BasisS](UnsetteledCoordinateMapping_BasisS.md 'BoSSS.Foundation.UnsetteledCoordinateMapping.BasisS')).<br/> |
| [GetSubvectorIndices(SubGrid, bool, int[])](UnsetteledCoordinateMapping_GetSubvectorIndices_hX1Sz8UW8wsmhIbUCMKNPQ.md 'BoSSS.Foundation.UnsetteledCoordinateMapping.GetSubvectorIndices(BoSSS.Foundation.Grid.SubGrid, bool, int[])') | returns global unique indices which correlate to a certain sub-set of this mappings's basis ([BasisS](UnsetteledCoordinateMapping_BasisS.md 'BoSSS.Foundation.UnsetteledCoordinateMapping.BasisS')),<br/>and to cells in a certain sub-grid ([sgrd](UnsetteledCoordinateMapping_GetSubvectorIndices_hX1Sz8UW8wsmhIbUCMKNPQ.md#BoSSS_Foundation_UnsetteledCoordinateMapping_GetSubvectorIndices(BoSSS_Foundation_Grid_SubGrid_bool_int__)_sgrd 'BoSSS.Foundation.UnsetteledCoordinateMapping.GetSubvectorIndices(BoSSS.Foundation.Grid.SubGrid, bool, int[]).sgrd')).<br/> |
| [GetTotalNoOfCoordinatesPerCell(int)](UnsetteledCoordinateMapping_GetTotalNoOfCoordinatesPerCell_nygKEHRh9tuTATWNAxRw+w.md 'BoSSS.Foundation.UnsetteledCoordinateMapping.GetTotalNoOfCoordinatesPerCell(int)') |  |
| [GetTotalNoOfDOFs()](UnsetteledCoordinateMapping_GetTotalNoOfDOFs().md 'BoSSS.Foundation.UnsetteledCoordinateMapping.GetTotalNoOfDOFs()') | the sum of [GetLocalNoOfDOFs()](UnsetteledCoordinateMapping_GetLocalNoOfDOFs().md 'BoSSS.Foundation.UnsetteledCoordinateMapping.GetLocalNoOfDOFs()') over all MPI processors in communicator [MPI.Wrappers.MPI_Comm](https://docs.microsoft.com/en-us/dotnet/api/MPI.Wrappers.MPI_Comm 'MPI.Wrappers.MPI_Comm').<br/> |
| [Global2LocalIndex(long)](UnsetteledCoordinateMapping_Global2LocalIndex_XnJ5uNYiX9Jh1YZQLzGvIw.md 'BoSSS.Foundation.UnsetteledCoordinateMapping.Global2LocalIndex(long)') | converts a global unique coordinate index into a local unique coordinate index<br/> |
| [GlobalUniqueCoordinateIndex_FromGlobal(int, long, int)](UnsetteledCoordinateMapping_GlobalUniqueCoordinateIndex_FromGlobal_Lm8p4odrfXTn6mbnefdMfg.md 'BoSSS.Foundation.UnsetteledCoordinateMapping.GlobalUniqueCoordinateIndex_FromGlobal(int, long, int)') | computes a global unique coordinate index ("global" means over all MPI processors)<br/>from a global field coordinate index (i.e. the tuple of field index <br/>[find](UnsetteledCoordinateMapping_GlobalUniqueCoordinateIndex_FromGlobal_Lm8p4odrfXTn6mbnefdMfg.md#BoSSS_Foundation_UnsetteledCoordinateMapping_GlobalUniqueCoordinateIndex_FromGlobal(int_long_int)_find 'BoSSS.Foundation.UnsetteledCoordinateMapping.GlobalUniqueCoordinateIndex_FromGlobal(int, long, int).find'), global cell index [jGlobal](UnsetteledCoordinateMapping_GlobalUniqueCoordinateIndex_FromGlobal_Lm8p4odrfXTn6mbnefdMfg.md#BoSSS_Foundation_UnsetteledCoordinateMapping_GlobalUniqueCoordinateIndex_FromGlobal(int_long_int)_jGlobal 'BoSSS.Foundation.UnsetteledCoordinateMapping.GlobalUniqueCoordinateIndex_FromGlobal(int, long, int).jGlobal') and <br/>DG coordinate index [n](UnsetteledCoordinateMapping_GlobalUniqueCoordinateIndex_FromGlobal_Lm8p4odrfXTn6mbnefdMfg.md#BoSSS_Foundation_UnsetteledCoordinateMapping_GlobalUniqueCoordinateIndex_FromGlobal(int_long_int)_n 'BoSSS.Foundation.UnsetteledCoordinateMapping.GlobalUniqueCoordinateIndex_FromGlobal(int, long, int).n')).<br/>this index is unique over all fields (in this mapping), over all cells, over all basis functions;<br/> |
| [GlobalUniqueCoordinateIndex(int, int, int)](UnsetteledCoordinateMapping_GlobalUniqueCoordinateIndex_UQU7VgY7R0r2aV8OTWMY9A.md 'BoSSS.Foundation.UnsetteledCoordinateMapping.GlobalUniqueCoordinateIndex(int, int, int)') | computes a global unique coordinate index ("global" means over all MPI processors)<br/>from a local field coordinate index (i.e. the tuple of field index <br/>[find](UnsetteledCoordinateMapping_GlobalUniqueCoordinateIndex_UQU7VgY7R0r2aV8OTWMY9A.md#BoSSS_Foundation_UnsetteledCoordinateMapping_GlobalUniqueCoordinateIndex(int_int_int)_find 'BoSSS.Foundation.UnsetteledCoordinateMapping.GlobalUniqueCoordinateIndex(int, int, int).find'), local cell index [j](UnsetteledCoordinateMapping_GlobalUniqueCoordinateIndex_UQU7VgY7R0r2aV8OTWMY9A.md#BoSSS_Foundation_UnsetteledCoordinateMapping_GlobalUniqueCoordinateIndex(int_int_int)_j 'BoSSS.Foundation.UnsetteledCoordinateMapping.GlobalUniqueCoordinateIndex(int, int, int).j') and <br/>DG coordinate index [n](UnsetteledCoordinateMapping_GlobalUniqueCoordinateIndex_UQU7VgY7R0r2aV8OTWMY9A.md#BoSSS_Foundation_UnsetteledCoordinateMapping_GlobalUniqueCoordinateIndex(int_int_int)_n 'BoSSS.Foundation.UnsetteledCoordinateMapping.GlobalUniqueCoordinateIndex(int, int, int).n')).<br/> |
| [Local2GlobalIndex(int)](UnsetteledCoordinateMapping_Local2GlobalIndex_jbAomAXkpG3sN4c9yYH3vA.md 'BoSSS.Foundation.UnsetteledCoordinateMapping.Local2GlobalIndex(int)') | converts a local unique coordinate index into a global unique coordinate index<br/> |
| [LocalFieldCoordinateIndex(int, int, int, int)](UnsetteledCoordinateMapping_LocalFieldCoordinateIndex_wMv8Agi_lm+tFEKUwajUUw.md 'BoSSS.Foundation.UnsetteledCoordinateMapping.LocalFieldCoordinateIndex(int, int, int, int)') | inverse mapping of [LocalUniqueCoordinateIndex(int, int, int)](UnsetteledCoordinateMapping_LocalUniqueCoordinateIndex_ybL+Ai4Pu_3wL+04jbQQVg.md 'BoSSS.Foundation.UnsetteledCoordinateMapping.LocalUniqueCoordinateIndex(int, int, int)');<br/> |
| [LocalUniqueCoordinateIndex(int, int, int)](UnsetteledCoordinateMapping_LocalUniqueCoordinateIndex_ybL+Ai4Pu_3wL+04jbQQVg.md 'BoSSS.Foundation.UnsetteledCoordinateMapping.LocalUniqueCoordinateIndex(int, int, int)') | computes a local unique coordinate index ("local" means local on this processor);<br/>this index is unique over all fields (in this mapping), over all cells, over all basis functions, <br/>but it's only locally (on this processor) valid.<br/>A local index in the update range (smaller than [NUpdate](https://docs.microsoft.com/en-us/dotnet/api/NUpdate 'NUpdate')) can be converted into <br/>a global index by adding [ilPSP.Partitioning.i0](https://docs.microsoft.com/en-us/dotnet/api/ilPSP.Partitioning.i0 'ilPSP.Partitioning.i0').<br/> |
| [TransformLocalExternal(int, int, int)](UnsetteledCoordinateMapping_TransformLocalExternal_wJGtI936Woa4s5F3sG_4wQ.md 'BoSSS.Foundation.UnsetteledCoordinateMapping.TransformLocalExternal(int, int, int)') | finds the owning processor ([TargetProc](UnsetteledCoordinateMapping_TransformLocalExternal_wJGtI936Woa4s5F3sG_4wQ.md#BoSSS_Foundation_UnsetteledCoordinateMapping_TransformLocalExternal(int_int_int)_TargetProc 'BoSSS.Foundation.UnsetteledCoordinateMapping.TransformLocalExternal(int, int, int).TargetProc')) and the local index on this processor <br/>([iLocalTargetProc](UnsetteledCoordinateMapping_TransformLocalExternal_wJGtI936Woa4s5F3sG_4wQ.md#BoSSS_Foundation_UnsetteledCoordinateMapping_TransformLocalExternal(int_int_int)_iLocalTargetProc 'BoSSS.Foundation.UnsetteledCoordinateMapping.TransformLocalExternal(int, int, int).iLocalTargetProc')) which corresponds to <br/>a local index in the external range of this processor.<br/> |

| Operators | |
| :--- | :--- |
| [implicit operator Basis[](UnsetteledCoordinateMapping)](UnsetteledCoordinateMapping_op_Implicit_pGe1liJTLbAt_IltMrggmw.md 'BoSSS.Foundation.UnsetteledCoordinateMapping.op_Implicit BoSSS.Foundation.Basis[](BoSSS.Foundation.UnsetteledCoordinateMapping)') | implicit conversion<br/> |
| [implicit operator UnsetteledCoordinateMapping(Basis[])](UnsetteledCoordinateMapping_op_Implicit_XPJaSfmIYkcDWNEAqQdQlw.md 'BoSSS.Foundation.UnsetteledCoordinateMapping.op_Implicit BoSSS.Foundation.UnsetteledCoordinateMapping(BoSSS.Foundation.Basis[])') | implicit conversion<br/> |
