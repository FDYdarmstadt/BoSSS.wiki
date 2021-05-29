#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Grid](BoSSS_Foundation_Grid.md 'BoSSS.Foundation.Grid').[EdgeMask](EdgeMask.md 'BoSSS.Foundation.Grid.EdgeMask')
## EdgeMask.GetFullMask(IGridData, MaskType) Method
Retrieves a mask containing all edges (i.e. returns the  
complement of [GetEmptyMask(IGridData, MaskType)](EdgeMask_GetEmptyMask_+FqEiKBXMo7m8wN0BJZb4A.md 'BoSSS.Foundation.Grid.EdgeMask.GetEmptyMask(BoSSS.Foundation.Grid.IGridData, BoSSS.Foundation.Grid.MaskType)'))  
```csharp
public static BoSSS.Foundation.Grid.EdgeMask GetFullMask(BoSSS.Foundation.Grid.IGridData gridDat, BoSSS.Foundation.Grid.MaskType mt);
```
#### Parameters
<a name='BoSSS_Foundation_Grid_EdgeMask_GetFullMask(BoSSS_Foundation_Grid_IGridData_BoSSS_Foundation_Grid_MaskType)_gridDat'></a>
`gridDat` [IGridData](IGridData.md 'BoSSS.Foundation.Grid.IGridData')  
Grid data that the returned mask will be assigned with  
  
<a name='BoSSS_Foundation_Grid_EdgeMask_GetFullMask(BoSSS_Foundation_Grid_IGridData_BoSSS_Foundation_Grid_MaskType)_mt'></a>
`mt` [MaskType](MaskType.md 'BoSSS.Foundation.Grid.MaskType')  
[MaskType](ExecutionMask_MaskType.md 'BoSSS.Foundation.Grid.ExecutionMask.MaskType')
  
#### Returns
[EdgeMask](EdgeMask.md 'BoSSS.Foundation.Grid.EdgeMask')  
A full mask
