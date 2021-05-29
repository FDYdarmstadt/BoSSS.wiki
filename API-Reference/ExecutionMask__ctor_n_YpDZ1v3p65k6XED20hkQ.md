#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Grid](BoSSS_Foundation_Grid.md 'BoSSS.Foundation.Grid').[ExecutionMask](ExecutionMask.md 'BoSSS.Foundation.Grid.ExecutionMask')
## ExecutionMask.ExecutionMask(IGridData, IEnumerable&lt;int&gt;, MaskType) Constructor
Compiles an quadrature execution mask from a set of indices  
```csharp
protected ExecutionMask(BoSSS.Foundation.Grid.IGridData grddat, System.Collections.Generic.IEnumerable<int> Indices, BoSSS.Foundation.Grid.MaskType __MaskType);
```
#### Parameters
<a name='BoSSS_Foundation_Grid_ExecutionMask_ExecutionMask(BoSSS_Foundation_Grid_IGridData_System_Collections_Generic_IEnumerable_int__BoSSS_Foundation_Grid_MaskType)_grddat'></a>
`grddat` [IGridData](IGridData.md 'BoSSS.Foundation.Grid.IGridData')  
the grid that this mask will be associated with;  
  
<a name='BoSSS_Foundation_Grid_ExecutionMask_ExecutionMask(BoSSS_Foundation_Grid_IGridData_System_Collections_Generic_IEnumerable_int__BoSSS_Foundation_Grid_MaskType)_Indices'></a>
`Indices` [System.Collections.Generic.IEnumerable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')  
A list of indices, duplicates are ignored  
  
<a name='BoSSS_Foundation_Grid_ExecutionMask_ExecutionMask(BoSSS_Foundation_Grid_IGridData_System_Collections_Generic_IEnumerable_int__BoSSS_Foundation_Grid_MaskType)___MaskType'></a>
`__MaskType` [MaskType](MaskType.md 'BoSSS.Foundation.Grid.MaskType')  
[MaskType](ExecutionMask_MaskType.md 'BoSSS.Foundation.Grid.ExecutionMask.MaskType')
  
