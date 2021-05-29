#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation](BoSSS_Foundation.md 'BoSSS.Foundation').[DGField](DGField.md 'BoSSS.Foundation.DGField')
## DGField.ProjectProduct(double, DGField, DGField, CellMask) Method
Accumulates the DG-projection (with respect to the DG-basis  
of this field, [Basis](DGField_Basis.md 'BoSSS.Foundation.DGField.Basis')) of <br />[alpha](DGField_ProjectProduct_0QIM88rRDj0vaN4aTW+pDQ.md#BoSSS_Foundation_DGField_ProjectProduct(double_BoSSS_Foundation_DGField_BoSSS_Foundation_DGField_BoSSS_Foundation_Grid_CellMask)_alpha 'BoSSS.Foundation.DGField.ProjectProduct(double, BoSSS.Foundation.DGField, BoSSS.Foundation.DGField, BoSSS.Foundation.Grid.CellMask).alpha')*[a](DGField_ProjectProduct_0QIM88rRDj0vaN4aTW+pDQ.md#BoSSS_Foundation_DGField_ProjectProduct(double_BoSSS_Foundation_DGField_BoSSS_Foundation_DGField_BoSSS_Foundation_Grid_CellMask)_a 'BoSSS.Foundation.DGField.ProjectProduct(double, BoSSS.Foundation.DGField, BoSSS.Foundation.DGField, BoSSS.Foundation.Grid.CellMask).a')*[b](DGField_ProjectProduct_0QIM88rRDj0vaN4aTW+pDQ.md#BoSSS_Foundation_DGField_ProjectProduct(double_BoSSS_Foundation_DGField_BoSSS_Foundation_DGField_BoSSS_Foundation_Grid_CellMask)_b 'BoSSS.Foundation.DGField.ProjectProduct(double, BoSSS.Foundation.DGField, BoSSS.Foundation.DGField, BoSSS.Foundation.Grid.CellMask).b') to this field;  
```csharp
public void ProjectProduct(double alpha, BoSSS.Foundation.DGField a, BoSSS.Foundation.DGField b, BoSSS.Foundation.Grid.CellMask em);
```
#### Parameters
<a name='BoSSS_Foundation_DGField_ProjectProduct(double_BoSSS_Foundation_DGField_BoSSS_Foundation_DGField_BoSSS_Foundation_Grid_CellMask)_alpha'></a>
`alpha` [System.Double](https://docs.microsoft.com/en-us/dotnet/api/System.Double 'System.Double')  
scaling for [a](DGField_ProjectProduct_0QIM88rRDj0vaN4aTW+pDQ.md#BoSSS_Foundation_DGField_ProjectProduct(double_BoSSS_Foundation_DGField_BoSSS_Foundation_DGField_BoSSS_Foundation_Grid_CellMask)_a 'BoSSS.Foundation.DGField.ProjectProduct(double, BoSSS.Foundation.DGField, BoSSS.Foundation.DGField, BoSSS.Foundation.Grid.CellMask).a')*[b](DGField_ProjectProduct_0QIM88rRDj0vaN4aTW+pDQ.md#BoSSS_Foundation_DGField_ProjectProduct(double_BoSSS_Foundation_DGField_BoSSS_Foundation_DGField_BoSSS_Foundation_Grid_CellMask)_b 'BoSSS.Foundation.DGField.ProjectProduct(double, BoSSS.Foundation.DGField, BoSSS.Foundation.DGField, BoSSS.Foundation.Grid.CellMask).b')
  
<a name='BoSSS_Foundation_DGField_ProjectProduct(double_BoSSS_Foundation_DGField_BoSSS_Foundation_DGField_BoSSS_Foundation_Grid_CellMask)_a'></a>
`a` [DGField](DGField.md 'BoSSS.Foundation.DGField')  
1st multiplicand
  
<a name='BoSSS_Foundation_DGField_ProjectProduct(double_BoSSS_Foundation_DGField_BoSSS_Foundation_DGField_BoSSS_Foundation_Grid_CellMask)_b'></a>
`b` [DGField](DGField.md 'BoSSS.Foundation.DGField')  
2nd multiplicand
  
<a name='BoSSS_Foundation_DGField_ProjectProduct(double_BoSSS_Foundation_DGField_BoSSS_Foundation_DGField_BoSSS_Foundation_Grid_CellMask)_em'></a>
`em` [CellMask](CellMask.md 'BoSSS.Foundation.Grid.CellMask')  
An optional restriction to the domain in which the projection is computed (it may, e.g.  
be only required in boundary cells, so a computation over the whole domain   
would be a waste of computation power. A proper execution mask would be see e.g.   
[GridData.BoundaryCells](https://docs.microsoft.com/en-us/dotnet/api/GridData.BoundaryCells 'GridData.BoundaryCells').)<br />  
if null, the computation is carried out in the whole domain;  
  
