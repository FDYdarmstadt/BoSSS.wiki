#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Grid](BoSSS_Foundation_Grid.md 'BoSSS.Foundation.Grid').[SubGrid](SubGrid.md 'BoSSS.Foundation.Grid.SubGrid')
## SubGrid.CompressVector&lt;T1,T2&gt;(T2, T1, int) Method
```csharp
public void CompressVector<T1,T2>(T2 outp_SubGridVec, T1 inp_FullGridVec, out int period)
    where T1 : System.Collections.Generic.IList<double>
    where T2 : System.Collections.Generic.IList<double>;
```
#### Type parameters
<a name='BoSSS_Foundation_Grid_SubGrid_CompressVector_T1_T2_(T2_T1_int)_T1'></a>
`T1`  
  
<a name='BoSSS_Foundation_Grid_SubGrid_CompressVector_T1_T2_(T2_T1_int)_T2'></a>
`T2`  
  
#### Parameters
<a name='BoSSS_Foundation_Grid_SubGrid_CompressVector_T1_T2_(T2_T1_int)_outp_SubGridVec'></a>
`outp_SubGridVec` [T2](SubGrid_CompressVector_YjamL+IjVstrwD71SrvUuQ.md#BoSSS_Foundation_Grid_SubGrid_CompressVector_T1_T2_(T2_T1_int)_T2 'BoSSS.Foundation.Grid.SubGrid.CompressVector&lt;T1,T2&gt;(T2, T1, int).T2')  
output; vector associates with this subgrid  
  
<a name='BoSSS_Foundation_Grid_SubGrid_CompressVector_T1_T2_(T2_T1_int)_inp_FullGridVec'></a>
`inp_FullGridVec` [T1](SubGrid_CompressVector_YjamL+IjVstrwD71SrvUuQ.md#BoSSS_Foundation_Grid_SubGrid_CompressVector_T1_T2_(T2_T1_int)_T1 'BoSSS.Foundation.Grid.SubGrid.CompressVector&lt;T1,T2&gt;(T2, T1, int).T1')  
input; vector associated with the "full" grid, i.e. [GridData](SubGrid_GridData.md 'BoSSS.Foundation.Grid.SubGrid.GridData')
  
<a name='BoSSS_Foundation_Grid_SubGrid_CompressVector_T1_T2_(T2_T1_int)_period'></a>
`period` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
period, i.e.  (length/count of [inp_FullGridVec](SubGrid_CompressVector_YjamL+IjVstrwD71SrvUuQ.md#BoSSS_Foundation_Grid_SubGrid_CompressVector_T1_T2_(T2_T1_int)_inp_FullGridVec 'BoSSS.Foundation.Grid.SubGrid.CompressVector&lt;T1,T2&gt;(T2, T1, int).inp_FullGridVec'))/[LocalNoOfCells](SubGrid_LocalNoOfCells.md 'BoSSS.Foundation.Grid.SubGrid.LocalNoOfCells')
  
