#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation](BoSSS_Foundation.md 'BoSSS.Foundation').[DGField](DGField.md 'BoSSS.Foundation.DGField')
## DGField.ProjectQuotient(double, DGField, DGField, CellMask, bool) Method
Calculates the DG-projection (with respect to the DG-basis  
of this field, [Basis](DGField_Basis.md 'BoSSS.Foundation.DGField.Basis')) of   
[alpha](DGField_ProjectQuotient_jDoBJQyGp2cYyTcPobv3CA.md#BoSSS_Foundation_DGField_ProjectQuotient(double_BoSSS_Foundation_DGField_BoSSS_Foundation_DGField_BoSSS_Foundation_Grid_CellMask_bool)_alpha 'BoSSS.Foundation.DGField.ProjectQuotient(double, BoSSS.Foundation.DGField, BoSSS.Foundation.DGField, BoSSS.Foundation.Grid.CellMask, bool).alpha')*[a](DGField_ProjectQuotient_jDoBJQyGp2cYyTcPobv3CA.md#BoSSS_Foundation_DGField_ProjectQuotient(double_BoSSS_Foundation_DGField_BoSSS_Foundation_DGField_BoSSS_Foundation_Grid_CellMask_bool)_a 'BoSSS.Foundation.DGField.ProjectQuotient(double, BoSSS.Foundation.DGField, BoSSS.Foundation.DGField, BoSSS.Foundation.Grid.CellMask, bool).a')/[b](DGField_ProjectQuotient_jDoBJQyGp2cYyTcPobv3CA.md#BoSSS_Foundation_DGField_ProjectQuotient(double_BoSSS_Foundation_DGField_BoSSS_Foundation_DGField_BoSSS_Foundation_Grid_CellMask_bool)_b 'BoSSS.Foundation.DGField.ProjectQuotient(double, BoSSS.Foundation.DGField, BoSSS.Foundation.DGField, BoSSS.Foundation.Grid.CellMask, bool).b')  
and, depending on the value of [accumulateResult](DGField_ProjectQuotient_jDoBJQyGp2cYyTcPobv3CA.md#BoSSS_Foundation_DGField_ProjectQuotient(double_BoSSS_Foundation_DGField_BoSSS_Foundation_DGField_BoSSS_Foundation_Grid_CellMask_bool)_accumulateResult 'BoSSS.Foundation.DGField.ProjectQuotient(double, BoSSS.Foundation.DGField, BoSSS.Foundation.DGField, BoSSS.Foundation.Grid.CellMask, bool).accumulateResult'),  
either adds or assigns it to this field.  
```csharp
public virtual void ProjectQuotient(double alpha, BoSSS.Foundation.DGField a, BoSSS.Foundation.DGField b, BoSSS.Foundation.Grid.CellMask cm, bool accumulateResult);
```
#### Parameters
<a name='BoSSS_Foundation_DGField_ProjectQuotient(double_BoSSS_Foundation_DGField_BoSSS_Foundation_DGField_BoSSS_Foundation_Grid_CellMask_bool)_alpha'></a>
`alpha` [System.Double](https://docs.microsoft.com/en-us/dotnet/api/System.Double 'System.Double')  
scaling for [a](DGField_ProjectQuotient_jDoBJQyGp2cYyTcPobv3CA.md#BoSSS_Foundation_DGField_ProjectQuotient(double_BoSSS_Foundation_DGField_BoSSS_Foundation_DGField_BoSSS_Foundation_Grid_CellMask_bool)_a 'BoSSS.Foundation.DGField.ProjectQuotient(double, BoSSS.Foundation.DGField, BoSSS.Foundation.DGField, BoSSS.Foundation.Grid.CellMask, bool).a')*[b](DGField_ProjectQuotient_jDoBJQyGp2cYyTcPobv3CA.md#BoSSS_Foundation_DGField_ProjectQuotient(double_BoSSS_Foundation_DGField_BoSSS_Foundation_DGField_BoSSS_Foundation_Grid_CellMask_bool)_b 'BoSSS.Foundation.DGField.ProjectQuotient(double, BoSSS.Foundation.DGField, BoSSS.Foundation.DGField, BoSSS.Foundation.Grid.CellMask, bool).b')
  
<a name='BoSSS_Foundation_DGField_ProjectQuotient(double_BoSSS_Foundation_DGField_BoSSS_Foundation_DGField_BoSSS_Foundation_Grid_CellMask_bool)_a'></a>
`a` [DGField](DGField.md 'BoSSS.Foundation.DGField')  
1st multiplicand
  
<a name='BoSSS_Foundation_DGField_ProjectQuotient(double_BoSSS_Foundation_DGField_BoSSS_Foundation_DGField_BoSSS_Foundation_Grid_CellMask_bool)_b'></a>
`b` [DGField](DGField.md 'BoSSS.Foundation.DGField')  
2nd multiplicand
  
<a name='BoSSS_Foundation_DGField_ProjectQuotient(double_BoSSS_Foundation_DGField_BoSSS_Foundation_DGField_BoSSS_Foundation_Grid_CellMask_bool)_cm'></a>
`cm` [CellMask](CellMask.md 'BoSSS.Foundation.Grid.CellMask')  
optional restriction to computational domain  
  
<a name='BoSSS_Foundation_DGField_ProjectQuotient(double_BoSSS_Foundation_DGField_BoSSS_Foundation_DGField_BoSSS_Foundation_Grid_CellMask_bool)_accumulateResult'></a>
`accumulateResult` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Tells this method whether to accumulate (true) or not (false)  
  
