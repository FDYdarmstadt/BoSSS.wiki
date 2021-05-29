#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Grid](BoSSS_Foundation_Grid.md 'BoSSS.Foundation.Grid').[SubGrid](SubGrid.md 'BoSSS.Foundation.Grid.SubGrid')
## SubGrid.UncompressVector&lt;T1,T2&gt;(T1, T2, int) Method
```csharp
public void UncompressVector<T1,T2>(T1 outp_FullGridVec, T2 inp_SubGridVec, out int period)
    where T1 : System.Collections.Generic.IList<double>
    where T2 : System.Collections.Generic.IList<double>;
```
#### Type parameters
<a name='BoSSS_Foundation_Grid_SubGrid_UncompressVector_T1_T2_(T1_T2_int)_T1'></a>
`T1`  
  
<a name='BoSSS_Foundation_Grid_SubGrid_UncompressVector_T1_T2_(T1_T2_int)_T2'></a>
`T2`  
  
#### Parameters
<a name='BoSSS_Foundation_Grid_SubGrid_UncompressVector_T1_T2_(T1_T2_int)_outp_FullGridVec'></a>
`outp_FullGridVec` [T1](SubGrid_UncompressVector_fjcsTQKgXykv4H65ZHSyUA.md#BoSSS_Foundation_Grid_SubGrid_UncompressVector_T1_T2_(T1_T2_int)_T1 'BoSSS.Foundation.Grid.SubGrid.UncompressVector&lt;T1,T2&gt;(T1, T2, int).T1')  
output; vector associated with the "full" grid, i.e. [GridData](SubGrid_GridData.md 'BoSSS.Foundation.Grid.SubGrid.GridData')
  
<a name='BoSSS_Foundation_Grid_SubGrid_UncompressVector_T1_T2_(T1_T2_int)_inp_SubGridVec'></a>
`inp_SubGridVec` [T2](SubGrid_UncompressVector_fjcsTQKgXykv4H65ZHSyUA.md#BoSSS_Foundation_Grid_SubGrid_UncompressVector_T1_T2_(T1_T2_int)_T2 'BoSSS.Foundation.Grid.SubGrid.UncompressVector&lt;T1,T2&gt;(T1, T2, int).T2')  
input; vector associates with this subgrid  
  
<a name='BoSSS_Foundation_Grid_SubGrid_UncompressVector_T1_T2_(T1_T2_int)_period'></a>
`period` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
period, i.e.  (length/count of [outp_FullGridVec](SubGrid_UncompressVector_fjcsTQKgXykv4H65ZHSyUA.md#BoSSS_Foundation_Grid_SubGrid_UncompressVector_T1_T2_(T1_T2_int)_outp_FullGridVec 'BoSSS.Foundation.Grid.SubGrid.UncompressVector&lt;T1,T2&gt;(T1, T2, int).outp_FullGridVec'))/[LocalNoOfCells](SubGrid_LocalNoOfCells.md 'BoSSS.Foundation.Grid.SubGrid.LocalNoOfCells')
  
