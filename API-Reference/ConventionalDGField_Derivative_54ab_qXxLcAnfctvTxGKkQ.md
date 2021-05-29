#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation](BoSSS_Foundation.md 'BoSSS.Foundation').[ConventionalDGField](ConventionalDGField.md 'BoSSS.Foundation.ConventionalDGField')
## ConventionalDGField.Derivative(double, DGField, int, CellMask) Method
accumulates the derivative of DG field [f](ConventionalDGField_Derivative_54ab_qXxLcAnfctvTxGKkQ.md#BoSSS_Foundation_ConventionalDGField_Derivative(double_BoSSS_Foundation_DGField_int_BoSSS_Foundation_Grid_CellMask)_f 'BoSSS.Foundation.ConventionalDGField.Derivative(double, BoSSS.Foundation.DGField, int, BoSSS.Foundation.Grid.CellMask).f')   
(along the [d](ConventionalDGField_Derivative_54ab_qXxLcAnfctvTxGKkQ.md#BoSSS_Foundation_ConventionalDGField_Derivative(double_BoSSS_Foundation_DGField_int_BoSSS_Foundation_Grid_CellMask)_d 'BoSSS.Foundation.ConventionalDGField.Derivative(double, BoSSS.Foundation.DGField, int, BoSSS.Foundation.Grid.CellMask).d')-th axis) times [alpha](ConventionalDGField_Derivative_54ab_qXxLcAnfctvTxGKkQ.md#BoSSS_Foundation_ConventionalDGField_Derivative(double_BoSSS_Foundation_DGField_int_BoSSS_Foundation_Grid_CellMask)_alpha 'BoSSS.Foundation.ConventionalDGField.Derivative(double, BoSSS.Foundation.DGField, int, BoSSS.Foundation.Grid.CellMask).alpha')  
to this field, i.e. <br />  
this = this + [alpha](ConventionalDGField_Derivative_54ab_qXxLcAnfctvTxGKkQ.md#BoSSS_Foundation_ConventionalDGField_Derivative(double_BoSSS_Foundation_DGField_int_BoSSS_Foundation_Grid_CellMask)_alpha 'BoSSS.Foundation.ConventionalDGField.Derivative(double, BoSSS.Foundation.DGField, int, BoSSS.Foundation.Grid.CellMask).alpha')* \f$ \frac{\partial}{\partial x_d} \f$ [f](ConventionalDGField_Derivative_54ab_qXxLcAnfctvTxGKkQ.md#BoSSS_Foundation_ConventionalDGField_Derivative(double_BoSSS_Foundation_DGField_int_BoSSS_Foundation_Grid_CellMask)_f 'BoSSS.Foundation.ConventionalDGField.Derivative(double, BoSSS.Foundation.DGField, int, BoSSS.Foundation.Grid.CellMask).f');  
```csharp
public override void Derivative(double alpha, BoSSS.Foundation.DGField f, int d, BoSSS.Foundation.Grid.CellMask em);
```
#### Parameters
<a name='BoSSS_Foundation_ConventionalDGField_Derivative(double_BoSSS_Foundation_DGField_int_BoSSS_Foundation_Grid_CellMask)_alpha'></a>
`alpha` [System.Double](https://docs.microsoft.com/en-us/dotnet/api/System.Double 'System.Double')  
scaling of [f](ConventionalDGField_Derivative_54ab_qXxLcAnfctvTxGKkQ.md#BoSSS_Foundation_ConventionalDGField_Derivative(double_BoSSS_Foundation_DGField_int_BoSSS_Foundation_Grid_CellMask)_f 'BoSSS.Foundation.ConventionalDGField.Derivative(double, BoSSS.Foundation.DGField, int, BoSSS.Foundation.Grid.CellMask).f');  
  
<a name='BoSSS_Foundation_ConventionalDGField_Derivative(double_BoSSS_Foundation_DGField_int_BoSSS_Foundation_Grid_CellMask)_f'></a>
`f` [DGField](DGField.md 'BoSSS.Foundation.DGField')  
  
<a name='BoSSS_Foundation_ConventionalDGField_Derivative(double_BoSSS_Foundation_DGField_int_BoSSS_Foundation_Grid_CellMask)_d'></a>
`d` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
0 for the x-derivative, 1 for the y-derivative, 2 for the z-derivative  
  
<a name='BoSSS_Foundation_ConventionalDGField_Derivative(double_BoSSS_Foundation_DGField_int_BoSSS_Foundation_Grid_CellMask)_em'></a>
`em` [CellMask](CellMask.md 'BoSSS.Foundation.Grid.CellMask')  
An optional restriction to the domain in which the derivative is computed (it may, e.g.  
be only required in boundary cells, so a computation over the whole domain   
would be a waste of computation power. A proper execution mask for this case would be e.g.   
[BoSSS.Foundation.Grid.GridData.BoundaryCells](https://docs.microsoft.com/en-us/dotnet/api/BoSSS.Foundation.Grid.GridData.BoundaryCells 'BoSSS.Foundation.Grid.GridData.BoundaryCells').)<br />  
if null, the computation is carried out in the whole domain  
  
