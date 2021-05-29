#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation](BoSSS_Foundation.md 'BoSSS.Foundation').[DGField](DGField.md 'BoSSS.Foundation.DGField')
## DGField.Laplacian(double, DGField, CellMask) Method
accumulates the Laplacian of field [f](DGField_Laplacian_wiQ49NRYkk6MkDNizggKYQ.md#BoSSS_Foundation_DGField_Laplacian(double_BoSSS_Foundation_DGField_BoSSS_Foundation_Grid_CellMask)_f 'BoSSS.Foundation.DGField.Laplacian(double, BoSSS.Foundation.DGField, BoSSS.Foundation.Grid.CellMask).f') times  
[alpha](DGField_Laplacian_wiQ49NRYkk6MkDNizggKYQ.md#BoSSS_Foundation_DGField_Laplacian(double_BoSSS_Foundation_DGField_BoSSS_Foundation_Grid_CellMask)_alpha 'BoSSS.Foundation.DGField.Laplacian(double, BoSSS.Foundation.DGField, BoSSS.Foundation.Grid.CellMask).alpha') to this field.  
```csharp
public virtual void Laplacian(double alpha, BoSSS.Foundation.DGField f, BoSSS.Foundation.Grid.CellMask em);
```
#### Parameters
<a name='BoSSS_Foundation_DGField_Laplacian(double_BoSSS_Foundation_DGField_BoSSS_Foundation_Grid_CellMask)_alpha'></a>
`alpha` [System.Double](https://docs.microsoft.com/en-us/dotnet/api/System.Double 'System.Double')  
  
<a name='BoSSS_Foundation_DGField_Laplacian(double_BoSSS_Foundation_DGField_BoSSS_Foundation_Grid_CellMask)_f'></a>
`f` [DGField](DGField.md 'BoSSS.Foundation.DGField')  
  
<a name='BoSSS_Foundation_DGField_Laplacian(double_BoSSS_Foundation_DGField_BoSSS_Foundation_Grid_CellMask)_em'></a>
`em` [CellMask](CellMask.md 'BoSSS.Foundation.Grid.CellMask')  
An optional restriction to the domain in which the derivative is  
computed (it may, e.g. be only required in boundary cells, so a  
computation over the whole domain would be a waste of computational  
power. A proper execution mask for this case would be e.g.   
[BoSSS.Foundation.Grid.GridData.BoundaryCells](https://docs.microsoft.com/en-us/dotnet/api/BoSSS.Foundation.Grid.GridData.BoundaryCells 'BoSSS.Foundation.Grid.GridData.BoundaryCells').)<br />  
if null, the computation is carried out in the whole domain  
  
### Remarks
This method is based on  
[Derivative(double, DGField, int, CellMask)](DGField_Derivative_dlnaJFMvC465rbIw569mAw.md 'BoSSS.Foundation.DGField.Derivative(double, BoSSS.Foundation.DGField, int, BoSSS.Foundation.Grid.CellMask)'), i.e.  
it calculates derivatives by analytic cell-by-cell derivation of  
the DG polynomials;<br /> Note that of the Laplacian requires the  
allocation of a temporary DG field.  
