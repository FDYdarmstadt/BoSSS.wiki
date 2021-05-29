#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Grid](BoSSS_Foundation_Grid.md 'BoSSS.Foundation.Grid').[CellMask](CellMask.md 'BoSSS.Foundation.Grid.CellMask')
## CellMask.GetFullMask(IGridData, MaskType) Method
Retrieves a mask containing all cells (i.e. returns the  
complement of [GetEmptyMask(IGridData, MaskType)](CellMask_GetEmptyMask_RLIquY4BdZnXbrL1c63B3A.md 'BoSSS.Foundation.Grid.CellMask.GetEmptyMask(BoSSS.Foundation.Grid.IGridData, BoSSS.Foundation.Grid.MaskType)'))  
```csharp
public static BoSSS.Foundation.Grid.CellMask GetFullMask(BoSSS.Foundation.Grid.IGridData gridDat, BoSSS.Foundation.Grid.MaskType mt=BoSSS.Foundation.Grid.MaskType.Logical);
```
#### Parameters
<a name='BoSSS_Foundation_Grid_CellMask_GetFullMask(BoSSS_Foundation_Grid_IGridData_BoSSS_Foundation_Grid_MaskType)_gridDat'></a>
`gridDat` [IGridData](IGridData.md 'BoSSS.Foundation.Grid.IGridData')  
Grid data that the returned mask will be assigned with  
  
<a name='BoSSS_Foundation_Grid_CellMask_GetFullMask(BoSSS_Foundation_Grid_IGridData_BoSSS_Foundation_Grid_MaskType)_mt'></a>
`mt` [MaskType](MaskType.md 'BoSSS.Foundation.Grid.MaskType')  
[MaskType](ExecutionMask_MaskType.md 'BoSSS.Foundation.Grid.ExecutionMask.MaskType')
  
#### Returns
[CellMask](CellMask.md 'BoSSS.Foundation.Grid.CellMask')  
A full mask
