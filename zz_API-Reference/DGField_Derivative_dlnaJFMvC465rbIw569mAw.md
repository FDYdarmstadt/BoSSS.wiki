#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation](BoSSS_Foundation.md 'BoSSS.Foundation').[DGField](DGField.md 'BoSSS.Foundation.DGField')
## DGField.Derivative(double, DGField, int, CellMask) Method
symbolic derivation, cell-by-cell;<br />  
accumulates the derivative of DG field [f](DGField_Derivative_dlnaJFMvC465rbIw569mAw.md#BoSSS_Foundation_DGField_Derivative(double_BoSSS_Foundation_DGField_int_BoSSS_Foundation_Grid_CellMask)_f 'BoSSS.Foundation.DGField.Derivative(double, BoSSS.Foundation.DGField, int, BoSSS.Foundation.Grid.CellMask).f')   
(along the [d](DGField_Derivative_dlnaJFMvC465rbIw569mAw.md#BoSSS_Foundation_DGField_Derivative(double_BoSSS_Foundation_DGField_int_BoSSS_Foundation_Grid_CellMask)_d 'BoSSS.Foundation.DGField.Derivative(double, BoSSS.Foundation.DGField, int, BoSSS.Foundation.Grid.CellMask).d')-th axis) times [alpha](DGField_Derivative_dlnaJFMvC465rbIw569mAw.md#BoSSS_Foundation_DGField_Derivative(double_BoSSS_Foundation_DGField_int_BoSSS_Foundation_Grid_CellMask)_alpha 'BoSSS.Foundation.DGField.Derivative(double, BoSSS.Foundation.DGField, int, BoSSS.Foundation.Grid.CellMask).alpha')  
to this field, i.e. <br />  
this = this + [alpha](DGField_Derivative_dlnaJFMvC465rbIw569mAw.md#BoSSS_Foundation_DGField_Derivative(double_BoSSS_Foundation_DGField_int_BoSSS_Foundation_Grid_CellMask)_alpha 'BoSSS.Foundation.DGField.Derivative(double, BoSSS.Foundation.DGField, int, BoSSS.Foundation.Grid.CellMask).alpha')  
\f$ \cdot \frac{\partial}{\partial x_d}  \f$ [f](DGField_Derivative_dlnaJFMvC465rbIw569mAw.md#BoSSS_Foundation_DGField_Derivative(double_BoSSS_Foundation_DGField_int_BoSSS_Foundation_Grid_CellMask)_f 'BoSSS.Foundation.DGField.Derivative(double, BoSSS.Foundation.DGField, int, BoSSS.Foundation.Grid.CellMask).f');  
```csharp
public abstract void Derivative(double alpha, BoSSS.Foundation.DGField f, int d, BoSSS.Foundation.Grid.CellMask em);
```
#### Parameters
<a name='BoSSS_Foundation_DGField_Derivative(double_BoSSS_Foundation_DGField_int_BoSSS_Foundation_Grid_CellMask)_alpha'></a>
`alpha` [System.Double](https://docs.microsoft.com/en-us/dotnet/api/System.Double 'System.Double')  
scaling of [f](DGField_Derivative_dlnaJFMvC465rbIw569mAw.md#BoSSS_Foundation_DGField_Derivative(double_BoSSS_Foundation_DGField_int_BoSSS_Foundation_Grid_CellMask)_f 'BoSSS.Foundation.DGField.Derivative(double, BoSSS.Foundation.DGField, int, BoSSS.Foundation.Grid.CellMask).f');  
  
<a name='BoSSS_Foundation_DGField_Derivative(double_BoSSS_Foundation_DGField_int_BoSSS_Foundation_Grid_CellMask)_f'></a>
`f` [DGField](DGField.md 'BoSSS.Foundation.DGField')  
  
<a name='BoSSS_Foundation_DGField_Derivative(double_BoSSS_Foundation_DGField_int_BoSSS_Foundation_Grid_CellMask)_d'></a>
`d` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
0 for the x-derivative, 1 for the y-derivative, 2 for the  
z-derivative  
  
<a name='BoSSS_Foundation_DGField_Derivative(double_BoSSS_Foundation_DGField_int_BoSSS_Foundation_Grid_CellMask)_em'></a>
`em` [CellMask](CellMask.md 'BoSSS.Foundation.Grid.CellMask')  
An optional restriction to the domain in which the derivative is  
computed (it may, e.g. be only required in boundary cells, so a  
computation over the whole domain would be a waste of computational  
power. A proper execution mask for this case would be e.g.   
[BoSSS.Foundation.Grid.GridData.BoundaryCells](https://docs.microsoft.com/en-us/dotnet/api/BoSSS.Foundation.Grid.GridData.BoundaryCells 'BoSSS.Foundation.Grid.GridData.BoundaryCells').)<br />  
if null, the computation is carried out in the whole domain  
  
### Remarks
The derivative is calculated by a cell-by-cell (symbolic)  
derivation of the DG polynomials, therefor the (effective) DG  
polynomial degree is one lower than the degree of  
[f](DGField_Derivative_dlnaJFMvC465rbIw569mAw.md#BoSSS_Foundation_DGField_Derivative(double_BoSSS_Foundation_DGField_int_BoSSS_Foundation_Grid_CellMask)_f 'BoSSS.Foundation.DGField.Derivative(double, BoSSS.Foundation.DGField, int, BoSSS.Foundation.Grid.CellMask).f');<br />  
In comparison to [DerivativeByFlux(double, DGField, int, SubGrid, SubGridBoundaryModes)](DGField_DerivativeByFlux_eZe51zEEWLb2c6wGDTQ2zw.md 'BoSSS.Foundation.DGField.DerivativeByFlux(double, BoSSS.Foundation.DGField, int, BoSSS.Foundation.Grid.SubGrid, BoSSS.Foundation.SubGridBoundaryModes)'), this method should  
be much faster, because no quadrature is involved;  
