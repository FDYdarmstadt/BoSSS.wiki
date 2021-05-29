#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Grid](BoSSS_Foundation_Grid.md 'BoSSS.Foundation.Grid').[ExecutionMask](ExecutionMask.md 'BoSSS.Foundation.Grid.ExecutionMask')
## ExecutionMask.ExecutionMask(IGridData, int[], MaskType) Constructor
For those users who know what they are doing, here   
a fast version without any 'compilation'; The parameters are not  
checked;  
```csharp
protected ExecutionMask(BoSSS.Foundation.Grid.IGridData grddat, int[] _Sequence, BoSSS.Foundation.Grid.MaskType __MaskType);
```
#### Parameters
<a name='BoSSS_Foundation_Grid_ExecutionMask_ExecutionMask(BoSSS_Foundation_Grid_IGridData_int___BoSSS_Foundation_Grid_MaskType)_grddat'></a>
`grddat` [IGridData](IGridData.md 'BoSSS.Foundation.Grid.IGridData')  
the grid that this mask will be associated with;  
  
<a name='BoSSS_Foundation_Grid_ExecutionMask_ExecutionMask(BoSSS_Foundation_Grid_IGridData_int___BoSSS_Foundation_Grid_MaskType)__Sequence'></a>
`_Sequence` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
encoding of the quadrature execution mask:   
<list type="bullet">
  <item>
              entry <em>i</em> is positive number <em>v</em>:
              A <see cref="T:BoSSS.Foundation.Grid.Chunk" /> with <see cref="F:BoSSS.Foundation.Grid.Chunk.i0" />==<em>v</em>-1 and
              <see cref="F:BoSSS.Foundation.Grid.Chunk.Len" />==1;
             </item>
  <item>
              entry <em>i</em> is negative number <em>v</em>:
              A <see cref="T:BoSSS.Foundation.Grid.Chunk" /> with <see cref="F:BoSSS.Foundation.Grid.Chunk.i0" />== -<em>v</em>-1 and
              <see cref="F:BoSSS.Foundation.Grid.Chunk.Len" />==<see cref="F:BoSSS.Foundation.Grid.ExecutionMask.Sequence" />[<em>i</em>+1];
             </item>
</list>
  
<a name='BoSSS_Foundation_Grid_ExecutionMask_ExecutionMask(BoSSS_Foundation_Grid_IGridData_int___BoSSS_Foundation_Grid_MaskType)___MaskType'></a>
`__MaskType` [MaskType](MaskType.md 'BoSSS.Foundation.Grid.MaskType')  
[MaskType](ExecutionMask_MaskType.md 'BoSSS.Foundation.Grid.ExecutionMask.MaskType')
  
