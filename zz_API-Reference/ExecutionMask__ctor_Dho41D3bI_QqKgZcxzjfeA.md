#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Grid](BoSSS_Foundation_Grid.md 'BoSSS.Foundation.Grid').[ExecutionMask](ExecutionMask.md 'BoSSS.Foundation.Grid.ExecutionMask')
## ExecutionMask.ExecutionMask(IGridData, BitArray, MaskType) Constructor
Builds an execution mask from a bit array. If an entry is set to  
true in the bit array, it indicates that an element should be part  
of the execution mask.  
```csharp
protected ExecutionMask(BoSSS.Foundation.Grid.IGridData grddat, System.Collections.BitArray Mask, BoSSS.Foundation.Grid.MaskType __MaskType);
```
#### Parameters
<a name='BoSSS_Foundation_Grid_ExecutionMask_ExecutionMask(BoSSS_Foundation_Grid_IGridData_System_Collections_BitArray_BoSSS_Foundation_Grid_MaskType)_grddat'></a>
`grddat` [IGridData](IGridData.md 'BoSSS.Foundation.Grid.IGridData')  
the grid that this mask will be associated with;  
  
<a name='BoSSS_Foundation_Grid_ExecutionMask_ExecutionMask(BoSSS_Foundation_Grid_IGridData_System_Collections_BitArray_BoSSS_Foundation_Grid_MaskType)_Mask'></a>
`Mask` [System.Collections.BitArray](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.BitArray 'System.Collections.BitArray')  
The mask as [System.Collections.BitArray](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.BitArray 'System.Collections.BitArray')
  
<a name='BoSSS_Foundation_Grid_ExecutionMask_ExecutionMask(BoSSS_Foundation_Grid_IGridData_System_Collections_BitArray_BoSSS_Foundation_Grid_MaskType)___MaskType'></a>
`__MaskType` [MaskType](MaskType.md 'BoSSS.Foundation.Grid.MaskType')  
[MaskType](ExecutionMask_MaskType.md 'BoSSS.Foundation.Grid.ExecutionMask.MaskType')
  
