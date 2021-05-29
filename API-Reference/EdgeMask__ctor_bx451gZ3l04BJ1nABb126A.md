#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Grid](BoSSS_Foundation_Grid.md 'BoSSS.Foundation.Grid').[EdgeMask](EdgeMask.md 'BoSSS.Foundation.Grid.EdgeMask')
## EdgeMask.EdgeMask(IGridData, IEnumerable&lt;Chunk&gt;, MaskType) Constructor
compiles an quadrature execution mask from a set of chunks  
```csharp
protected EdgeMask(BoSSS.Foundation.Grid.IGridData grddat, System.Collections.Generic.IEnumerable<BoSSS.Foundation.Grid.Chunk> Parts, BoSSS.Foundation.Grid.MaskType mt=BoSSS.Foundation.Grid.MaskType.Logical);
```
#### Parameters
<a name='BoSSS_Foundation_Grid_EdgeMask_EdgeMask(BoSSS_Foundation_Grid_IGridData_System_Collections_Generic_IEnumerable_BoSSS_Foundation_Grid_Chunk__BoSSS_Foundation_Grid_MaskType)_grddat'></a>
`grddat` [IGridData](IGridData.md 'BoSSS.Foundation.Grid.IGridData')  
the grid that this mask will be associated with;  
  
<a name='BoSSS_Foundation_Grid_EdgeMask_EdgeMask(BoSSS_Foundation_Grid_IGridData_System_Collections_Generic_IEnumerable_BoSSS_Foundation_Grid_Chunk__BoSSS_Foundation_Grid_MaskType)_Parts'></a>
`Parts` [System.Collections.Generic.IEnumerable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')[Chunk](Chunk.md 'BoSSS.Foundation.Grid.Chunk')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')  
a list of chunks, which may overlap  
  
<a name='BoSSS_Foundation_Grid_EdgeMask_EdgeMask(BoSSS_Foundation_Grid_IGridData_System_Collections_Generic_IEnumerable_BoSSS_Foundation_Grid_Chunk__BoSSS_Foundation_Grid_MaskType)_mt'></a>
`mt` [MaskType](MaskType.md 'BoSSS.Foundation.Grid.MaskType')  
[MaskType](ExecutionMask_MaskType.md 'BoSSS.Foundation.Grid.ExecutionMask.MaskType')
  
