#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Grid](BoSSS_Foundation_Grid.md 'BoSSS.Foundation.Grid').[EdgeMask](EdgeMask.md 'BoSSS.Foundation.Grid.EdgeMask')
## EdgeMask.EdgeMask(IGridData, Func&lt;double[],bool&gt;, MaskType) Constructor
ctor  
```csharp
public EdgeMask(BoSSS.Foundation.Grid.IGridData grddat, System.Func<double[],bool> GeomSelector, BoSSS.Foundation.Grid.MaskType mt=BoSSS.Foundation.Grid.MaskType.Logical);
```
#### Parameters
<a name='BoSSS_Foundation_Grid_EdgeMask_EdgeMask(BoSSS_Foundation_Grid_IGridData_System_Func_double___bool__BoSSS_Foundation_Grid_MaskType)_grddat'></a>
`grddat` [IGridData](IGridData.md 'BoSSS.Foundation.Grid.IGridData')  
  
<a name='BoSSS_Foundation_Grid_EdgeMask_EdgeMask(BoSSS_Foundation_Grid_IGridData_System_Func_double___bool__BoSSS_Foundation_Grid_MaskType)_GeomSelector'></a>
`GeomSelector` [System.Func&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')[System.Double](https://docs.microsoft.com/en-us/dotnet/api/System.Double 'System.Double')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')  
Returns true, if the edge with given center coordinate should be in the mask, otherwise false.  
  
<a name='BoSSS_Foundation_Grid_EdgeMask_EdgeMask(BoSSS_Foundation_Grid_IGridData_System_Func_double___bool__BoSSS_Foundation_Grid_MaskType)_mt'></a>
`mt` [MaskType](MaskType.md 'BoSSS.Foundation.Grid.MaskType')  
[MaskType](ExecutionMask_MaskType.md 'BoSSS.Foundation.Grid.ExecutionMask.MaskType')
  
