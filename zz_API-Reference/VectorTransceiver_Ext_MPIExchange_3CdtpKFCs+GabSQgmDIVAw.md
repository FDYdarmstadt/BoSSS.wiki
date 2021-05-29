#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Comm](BoSSS_Foundation_Comm.md 'BoSSS.Foundation.Comm').[VectorTransceiver_Ext](VectorTransceiver_Ext.md 'BoSSS.Foundation.Comm.VectorTransceiver_Ext')
## VectorTransceiver_Ext.MPIExchange&lt;Tlst,Titm&gt;(Tlst, IGridData) Method
most elegant way of MPI vector exchange....  
```csharp
public static void MPIExchange<Tlst,Titm>(this Tlst vector, BoSSS.Foundation.Grid.IGridData master)
    where Tlst : System.Collections.Generic.IList<Titm>
    where Titm : struct;
```
#### Type parameters
<a name='BoSSS_Foundation_Comm_VectorTransceiver_Ext_MPIExchange_Tlst_Titm_(Tlst_BoSSS_Foundation_Grid_IGridData)_Tlst'></a>
`Tlst`  
  
<a name='BoSSS_Foundation_Comm_VectorTransceiver_Ext_MPIExchange_Tlst_Titm_(Tlst_BoSSS_Foundation_Grid_IGridData)_Titm'></a>
`Titm`  
  
#### Parameters
<a name='BoSSS_Foundation_Comm_VectorTransceiver_Ext_MPIExchange_Tlst_Titm_(Tlst_BoSSS_Foundation_Grid_IGridData)_vector'></a>
`vector` [Tlst](VectorTransceiver_Ext_MPIExchange_3CdtpKFCs+GabSQgmDIVAw.md#BoSSS_Foundation_Comm_VectorTransceiver_Ext_MPIExchange_Tlst_Titm_(Tlst_BoSSS_Foundation_Grid_IGridData)_Tlst 'BoSSS.Foundation.Comm.VectorTransceiver_Ext.MPIExchange&lt;Tlst,Titm&gt;(Tlst, BoSSS.Foundation.Grid.IGridData).Tlst')  
  
<a name='BoSSS_Foundation_Comm_VectorTransceiver_Ext_MPIExchange_Tlst_Titm_(Tlst_BoSSS_Foundation_Grid_IGridData)_master'></a>
`master` [IGridData](IGridData.md 'BoSSS.Foundation.Grid.IGridData')  
  
