#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Comm](BoSSS_Foundation_Comm.md 'BoSSS.Foundation.Comm').[VectorTransceiver&lt;T,V&gt;](VectorTransceiver_T_V_.md 'BoSSS.Foundation.Comm.VectorTransceiver&lt;T,V&gt;')
## VectorTransceiver&lt;T,V&gt;.VectorTransceiver(IGridData, T, int) Constructor
ctor.  
```csharp
public VectorTransceiver(BoSSS.Foundation.Grid.IGridData master, T vector, int ItemsPerCell);
```
#### Parameters
<a name='BoSSS_Foundation_Comm_VectorTransceiver_T_V__VectorTransceiver(BoSSS_Foundation_Grid_IGridData_T_int)_master'></a>
`master` [IGridData](IGridData.md 'BoSSS.Foundation.Grid.IGridData')  
  
<a name='BoSSS_Foundation_Comm_VectorTransceiver_T_V__VectorTransceiver(BoSSS_Foundation_Grid_IGridData_T_int)_vector'></a>
`vector` [T](VectorTransceiver_T_V_.md#BoSSS_Foundation_Comm_VectorTransceiver_T_V__T 'BoSSS.Foundation.Comm.VectorTransceiver&lt;T,V&gt;.T')  
a vector of length J*[ItemsPerCell](VectorTransceiver_T_V___ctor_aOHefqVHUfKGGdPxCYHn2A.md#BoSSS_Foundation_Comm_VectorTransceiver_T_V__VectorTransceiver(BoSSS_Foundation_Grid_IGridData_T_int)_ItemsPerCell 'BoSSS.Foundation.Comm.VectorTransceiver&lt;T,V&gt;.VectorTransceiver(BoSSS.Foundation.Grid.IGridData, T, int).ItemsPerCell'), where J is the number of local cells (including ghost)
  
<a name='BoSSS_Foundation_Comm_VectorTransceiver_T_V__VectorTransceiver(BoSSS_Foundation_Grid_IGridData_T_int)_ItemsPerCell'></a>
`ItemsPerCell` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
the number of items that should be transmitted/received per cell
  
