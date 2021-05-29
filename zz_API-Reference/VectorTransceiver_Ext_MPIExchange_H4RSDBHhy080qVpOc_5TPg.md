#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Comm](BoSSS_Foundation_Comm.md 'BoSSS.Foundation.Comm').[VectorTransceiver_Ext](VectorTransceiver_Ext.md 'BoSSS.Foundation.Comm.VectorTransceiver_Ext')
## VectorTransceiver_Ext.MPIExchange(MultidimensionalArray, IGridData) Method
exchange of an [ilPSP.MultidimensionalArray](https://docs.microsoft.com/en-us/dotnet/api/ilPSP.MultidimensionalArray 'ilPSP.MultidimensionalArray')
```csharp
public static void MPIExchange(this ilPSP.MultidimensionalArray vector, BoSSS.Foundation.Grid.IGridData master);
```
#### Parameters
<a name='BoSSS_Foundation_Comm_VectorTransceiver_Ext_MPIExchange(ilPSP_MultidimensionalArray_BoSSS_Foundation_Grid_IGridData)_vector'></a>
`vector` [ilPSP.MultidimensionalArray](https://docs.microsoft.com/en-us/dotnet/api/ilPSP.MultidimensionalArray 'ilPSP.MultidimensionalArray')  
The array must be continuous and have zero offset;  
first dimension must match local number of cells (including external).  
  
<a name='BoSSS_Foundation_Comm_VectorTransceiver_Ext_MPIExchange(ilPSP_MultidimensionalArray_BoSSS_Foundation_Grid_IGridData)_master'></a>
`master` [IGridData](IGridData.md 'BoSSS.Foundation.Grid.IGridData')  
  
