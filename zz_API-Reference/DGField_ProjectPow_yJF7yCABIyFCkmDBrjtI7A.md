#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation](BoSSS_Foundation.md 'BoSSS.Foundation').[DGField](DGField.md 'BoSSS.Foundation.DGField')
## DGField.ProjectPow(double, DGField, double, CellMask) Method
Accumulates the DG-projection (with respect to the DG-basis  
of this field, [Basis](DGField_Basis.md 'BoSSS.Foundation.DGField.Basis')) of   
[alpha](DGField_ProjectPow_yJF7yCABIyFCkmDBrjtI7A.md#BoSSS_Foundation_DGField_ProjectPow(double_BoSSS_Foundation_DGField_double_BoSSS_Foundation_Grid_CellMask)_alpha 'BoSSS.Foundation.DGField.ProjectPow(double, BoSSS.Foundation.DGField, double, BoSSS.Foundation.Grid.CellMask).alpha')*[f](DGField_ProjectPow_yJF7yCABIyFCkmDBrjtI7A.md#BoSSS_Foundation_DGField_ProjectPow(double_BoSSS_Foundation_DGField_double_BoSSS_Foundation_Grid_CellMask)_f 'BoSSS.Foundation.DGField.ProjectPow(double, BoSSS.Foundation.DGField, double, BoSSS.Foundation.Grid.CellMask).f')^[pow](DGField_ProjectPow_yJF7yCABIyFCkmDBrjtI7A.md#BoSSS_Foundation_DGField_ProjectPow(double_BoSSS_Foundation_DGField_double_BoSSS_Foundation_Grid_CellMask)_pow 'BoSSS.Foundation.DGField.ProjectPow(double, BoSSS.Foundation.DGField, double, BoSSS.Foundation.Grid.CellMask).pow') to this field;  
```csharp
public virtual void ProjectPow(double alpha, BoSSS.Foundation.DGField f, double pow, BoSSS.Foundation.Grid.CellMask em);
```
#### Parameters
<a name='BoSSS_Foundation_DGField_ProjectPow(double_BoSSS_Foundation_DGField_double_BoSSS_Foundation_Grid_CellMask)_alpha'></a>
`alpha` [System.Double](https://docs.microsoft.com/en-us/dotnet/api/System.Double 'System.Double')  
scaling for accumulation
  
<a name='BoSSS_Foundation_DGField_ProjectPow(double_BoSSS_Foundation_DGField_double_BoSSS_Foundation_Grid_CellMask)_f'></a>
`f` [DGField](DGField.md 'BoSSS.Foundation.DGField')  
operand
  
<a name='BoSSS_Foundation_DGField_ProjectPow(double_BoSSS_Foundation_DGField_double_BoSSS_Foundation_Grid_CellMask)_pow'></a>
`pow` [System.Double](https://docs.microsoft.com/en-us/dotnet/api/System.Double 'System.Double')  
exponent
  
<a name='BoSSS_Foundation_DGField_ProjectPow(double_BoSSS_Foundation_DGField_double_BoSSS_Foundation_Grid_CellMask)_em'></a>
`em` [CellMask](CellMask.md 'BoSSS.Foundation.Grid.CellMask')  
An optional restriction to the domain in which the projection is  
computed (it may, e.g. be only required in boundary cells, so a  
computation over the whole domain would be a waste of computation  
power. A proper execution mask would be see e.g.   
[GridData.BoundaryCells](https://docs.microsoft.com/en-us/dotnet/api/GridData.BoundaryCells 'GridData.BoundaryCells').)  
if null, the computation is carried out in the whole domain;  
  
