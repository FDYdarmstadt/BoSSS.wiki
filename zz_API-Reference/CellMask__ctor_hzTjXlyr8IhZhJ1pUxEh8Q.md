#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Grid](BoSSS_Foundation_Grid.md 'BoSSS.Foundation.Grid').[CellMask](CellMask.md 'BoSSS.Foundation.Grid.CellMask')
## CellMask.CellMask(IGridData, BitArray, MaskType) Constructor
ctor  
```csharp
public CellMask(BoSSS.Foundation.Grid.IGridData grddat, System.Collections.BitArray mask, BoSSS.Foundation.Grid.MaskType mt=BoSSS.Foundation.Grid.MaskType.Logical);
```
#### Parameters
<a name='BoSSS_Foundation_Grid_CellMask_CellMask(BoSSS_Foundation_Grid_IGridData_System_Collections_BitArray_BoSSS_Foundation_Grid_MaskType)_grddat'></a>
`grddat` [IGridData](IGridData.md 'BoSSS.Foundation.Grid.IGridData')  
  
<a name='BoSSS_Foundation_Grid_CellMask_CellMask(BoSSS_Foundation_Grid_IGridData_System_Collections_BitArray_BoSSS_Foundation_Grid_MaskType)_mask'></a>
`mask` [System.Collections.BitArray](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.BitArray 'System.Collections.BitArray')  
a "true" entry for all cells in grid [grddat](CellMask__ctor_hzTjXlyr8IhZhJ1pUxEh8Q.md#BoSSS_Foundation_Grid_CellMask_CellMask(BoSSS_Foundation_Grid_IGridData_System_Collections_BitArray_BoSSS_Foundation_Grid_MaskType)_grddat 'BoSSS.Foundation.Grid.CellMask.CellMask(BoSSS.Foundation.Grid.IGridData, System.Collections.BitArray, BoSSS.Foundation.Grid.MaskType).grddat') that  
should be in the mask; The length of this array must not exceed  
[GridData.CellData.NoOfLocalUpdatedCells](https://docs.microsoft.com/en-us/dotnet/api/GridData.CellData.NoOfLocalUpdatedCells 'GridData.CellData.NoOfLocalUpdatedCells')
  
<a name='BoSSS_Foundation_Grid_CellMask_CellMask(BoSSS_Foundation_Grid_IGridData_System_Collections_BitArray_BoSSS_Foundation_Grid_MaskType)_mt'></a>
`mt` [MaskType](MaskType.md 'BoSSS.Foundation.Grid.MaskType')  
[MaskType](ExecutionMask_MaskType.md 'BoSSS.Foundation.Grid.ExecutionMask.MaskType')
  
