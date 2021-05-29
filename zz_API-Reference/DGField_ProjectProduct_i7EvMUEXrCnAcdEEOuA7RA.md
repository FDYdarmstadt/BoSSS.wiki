#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation](BoSSS_Foundation.md 'BoSSS.Foundation').[DGField](DGField.md 'BoSSS.Foundation.DGField')
## DGField.ProjectProduct(double, DGField, DGField, CellMask, bool) Method
Calculates the DG-projection (with respect to the DG-basis  
of this field, [Basis](DGField_Basis.md 'BoSSS.Foundation.DGField.Basis')) of   
[alpha](DGField_ProjectProduct_i7EvMUEXrCnAcdEEOuA7RA.md#BoSSS_Foundation_DGField_ProjectProduct(double_BoSSS_Foundation_DGField_BoSSS_Foundation_DGField_BoSSS_Foundation_Grid_CellMask_bool)_alpha 'BoSSS.Foundation.DGField.ProjectProduct(double, BoSSS.Foundation.DGField, BoSSS.Foundation.DGField, BoSSS.Foundation.Grid.CellMask, bool).alpha')*[a](DGField_ProjectProduct_i7EvMUEXrCnAcdEEOuA7RA.md#BoSSS_Foundation_DGField_ProjectProduct(double_BoSSS_Foundation_DGField_BoSSS_Foundation_DGField_BoSSS_Foundation_Grid_CellMask_bool)_a 'BoSSS.Foundation.DGField.ProjectProduct(double, BoSSS.Foundation.DGField, BoSSS.Foundation.DGField, BoSSS.Foundation.Grid.CellMask, bool).a')*[b](DGField_ProjectProduct_i7EvMUEXrCnAcdEEOuA7RA.md#BoSSS_Foundation_DGField_ProjectProduct(double_BoSSS_Foundation_DGField_BoSSS_Foundation_DGField_BoSSS_Foundation_Grid_CellMask_bool)_b 'BoSSS.Foundation.DGField.ProjectProduct(double, BoSSS.Foundation.DGField, BoSSS.Foundation.DGField, BoSSS.Foundation.Grid.CellMask, bool).b')  
and, depending on the value of [accumulateResult](DGField_ProjectProduct_i7EvMUEXrCnAcdEEOuA7RA.md#BoSSS_Foundation_DGField_ProjectProduct(double_BoSSS_Foundation_DGField_BoSSS_Foundation_DGField_BoSSS_Foundation_Grid_CellMask_bool)_accumulateResult 'BoSSS.Foundation.DGField.ProjectProduct(double, BoSSS.Foundation.DGField, BoSSS.Foundation.DGField, BoSSS.Foundation.Grid.CellMask, bool).accumulateResult'),  
either adds or assigns it to this field.  
```csharp
public virtual void ProjectProduct(double alpha, BoSSS.Foundation.DGField a, BoSSS.Foundation.DGField b, BoSSS.Foundation.Grid.CellMask em, bool accumulateResult);
```
#### Parameters
<a name='BoSSS_Foundation_DGField_ProjectProduct(double_BoSSS_Foundation_DGField_BoSSS_Foundation_DGField_BoSSS_Foundation_Grid_CellMask_bool)_alpha'></a>
`alpha` [System.Double](https://docs.microsoft.com/en-us/dotnet/api/System.Double 'System.Double')  
scaling for [a](DGField_ProjectProduct_i7EvMUEXrCnAcdEEOuA7RA.md#BoSSS_Foundation_DGField_ProjectProduct(double_BoSSS_Foundation_DGField_BoSSS_Foundation_DGField_BoSSS_Foundation_Grid_CellMask_bool)_a 'BoSSS.Foundation.DGField.ProjectProduct(double, BoSSS.Foundation.DGField, BoSSS.Foundation.DGField, BoSSS.Foundation.Grid.CellMask, bool).a')*[b](DGField_ProjectProduct_i7EvMUEXrCnAcdEEOuA7RA.md#BoSSS_Foundation_DGField_ProjectProduct(double_BoSSS_Foundation_DGField_BoSSS_Foundation_DGField_BoSSS_Foundation_Grid_CellMask_bool)_b 'BoSSS.Foundation.DGField.ProjectProduct(double, BoSSS.Foundation.DGField, BoSSS.Foundation.DGField, BoSSS.Foundation.Grid.CellMask, bool).b')
  
<a name='BoSSS_Foundation_DGField_ProjectProduct(double_BoSSS_Foundation_DGField_BoSSS_Foundation_DGField_BoSSS_Foundation_Grid_CellMask_bool)_a'></a>
`a` [DGField](DGField.md 'BoSSS.Foundation.DGField')  
1st multiplicand
  
<a name='BoSSS_Foundation_DGField_ProjectProduct(double_BoSSS_Foundation_DGField_BoSSS_Foundation_DGField_BoSSS_Foundation_Grid_CellMask_bool)_b'></a>
`b` [DGField](DGField.md 'BoSSS.Foundation.DGField')  
2nd multiplicand
  
<a name='BoSSS_Foundation_DGField_ProjectProduct(double_BoSSS_Foundation_DGField_BoSSS_Foundation_DGField_BoSSS_Foundation_Grid_CellMask_bool)_em'></a>
`em` [CellMask](CellMask.md 'BoSSS.Foundation.Grid.CellMask')  
An optional restriction to the domain in which the projection is  
computed (it may, e.g. be only required in boundary cells, so a  
computation over the whole domain would be a waste of computational  
power. A proper execution mask would be see e.g.   
[GridData.BoundaryCells](https://docs.microsoft.com/en-us/dotnet/api/GridData.BoundaryCells 'GridData.BoundaryCells').)<br />  
if null, the computation is carried out in the whole domain;  
  
<a name='BoSSS_Foundation_DGField_ProjectProduct(double_BoSSS_Foundation_DGField_BoSSS_Foundation_DGField_BoSSS_Foundation_Grid_CellMask_bool)_accumulateResult'></a>
`accumulateResult` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Tells this method whether to accumulate (true) or not (false)  
  
