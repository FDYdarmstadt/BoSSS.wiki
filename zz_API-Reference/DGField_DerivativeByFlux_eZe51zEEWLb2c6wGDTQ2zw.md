#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation](BoSSS_Foundation.md 'BoSSS.Foundation').[DGField](DGField.md 'BoSSS.Foundation.DGField')
## DGField.DerivativeByFlux(double, DGField, int, SubGrid, SubGridBoundaryModes) Method
accumulates the derivative of DG field [f](DGField_DerivativeByFlux_eZe51zEEWLb2c6wGDTQ2zw.md#BoSSS_Foundation_DGField_DerivativeByFlux(double_BoSSS_Foundation_DGField_int_BoSSS_Foundation_Grid_SubGrid_BoSSS_Foundation_SubGridBoundaryModes)_f 'BoSSS.Foundation.DGField.DerivativeByFlux(double, BoSSS.Foundation.DGField, int, BoSSS.Foundation.Grid.SubGrid, BoSSS.Foundation.SubGridBoundaryModes).f')   
(along the [d](DGField_DerivativeByFlux_eZe51zEEWLb2c6wGDTQ2zw.md#BoSSS_Foundation_DGField_DerivativeByFlux(double_BoSSS_Foundation_DGField_int_BoSSS_Foundation_Grid_SubGrid_BoSSS_Foundation_SubGridBoundaryModes)_d 'BoSSS.Foundation.DGField.DerivativeByFlux(double, BoSSS.Foundation.DGField, int, BoSSS.Foundation.Grid.SubGrid, BoSSS.Foundation.SubGridBoundaryModes).d')-th axis) times [alpha](DGField_DerivativeByFlux_eZe51zEEWLb2c6wGDTQ2zw.md#BoSSS_Foundation_DGField_DerivativeByFlux(double_BoSSS_Foundation_DGField_int_BoSSS_Foundation_Grid_SubGrid_BoSSS_Foundation_SubGridBoundaryModes)_alpha 'BoSSS.Foundation.DGField.DerivativeByFlux(double, BoSSS.Foundation.DGField, int, BoSSS.Foundation.Grid.SubGrid, BoSSS.Foundation.SubGridBoundaryModes).alpha')  
to this field, i.e. <br />  
this = this + [alpha](DGField_DerivativeByFlux_eZe51zEEWLb2c6wGDTQ2zw.md#BoSSS_Foundation_DGField_DerivativeByFlux(double_BoSSS_Foundation_DGField_int_BoSSS_Foundation_Grid_SubGrid_BoSSS_Foundation_SubGridBoundaryModes)_alpha 'BoSSS.Foundation.DGField.DerivativeByFlux(double, BoSSS.Foundation.DGField, int, BoSSS.Foundation.Grid.SubGrid, BoSSS.Foundation.SubGridBoundaryModes).alpha')* \f$ \frac{\partial}{\partial x_d} \f$ [f](DGField_DerivativeByFlux_eZe51zEEWLb2c6wGDTQ2zw.md#BoSSS_Foundation_DGField_DerivativeByFlux(double_BoSSS_Foundation_DGField_int_BoSSS_Foundation_Grid_SubGrid_BoSSS_Foundation_SubGridBoundaryModes)_f 'BoSSS.Foundation.DGField.DerivativeByFlux(double, BoSSS.Foundation.DGField, int, BoSSS.Foundation.Grid.SubGrid, BoSSS.Foundation.SubGridBoundaryModes).f');  
```csharp
public virtual void DerivativeByFlux(double alpha, BoSSS.Foundation.DGField f, int d, BoSSS.Foundation.Grid.SubGrid optionalSubGrid=null, BoSSS.Foundation.SubGridBoundaryModes bndMode=BoSSS.Foundation.SubGridBoundaryModes.OpenBoundary);
```
#### Parameters
<a name='BoSSS_Foundation_DGField_DerivativeByFlux(double_BoSSS_Foundation_DGField_int_BoSSS_Foundation_Grid_SubGrid_BoSSS_Foundation_SubGridBoundaryModes)_alpha'></a>
`alpha` [System.Double](https://docs.microsoft.com/en-us/dotnet/api/System.Double 'System.Double')  
scaling of [f](DGField_DerivativeByFlux_eZe51zEEWLb2c6wGDTQ2zw.md#BoSSS_Foundation_DGField_DerivativeByFlux(double_BoSSS_Foundation_DGField_int_BoSSS_Foundation_Grid_SubGrid_BoSSS_Foundation_SubGridBoundaryModes)_f 'BoSSS.Foundation.DGField.DerivativeByFlux(double, BoSSS.Foundation.DGField, int, BoSSS.Foundation.Grid.SubGrid, BoSSS.Foundation.SubGridBoundaryModes).f');  
  
<a name='BoSSS_Foundation_DGField_DerivativeByFlux(double_BoSSS_Foundation_DGField_int_BoSSS_Foundation_Grid_SubGrid_BoSSS_Foundation_SubGridBoundaryModes)_f'></a>
`f` [DGField](DGField.md 'BoSSS.Foundation.DGField')  
  
<a name='BoSSS_Foundation_DGField_DerivativeByFlux(double_BoSSS_Foundation_DGField_int_BoSSS_Foundation_Grid_SubGrid_BoSSS_Foundation_SubGridBoundaryModes)_d'></a>
`d` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
0 for the x-derivative, 1 for the y-derivative, 2 for the  
z-derivative  
  
<a name='BoSSS_Foundation_DGField_DerivativeByFlux(double_BoSSS_Foundation_DGField_int_BoSSS_Foundation_Grid_SubGrid_BoSSS_Foundation_SubGridBoundaryModes)_optionalSubGrid'></a>
`optionalSubGrid` [SubGrid](SubGrid.md 'BoSSS.Foundation.Grid.SubGrid')  
An optional restriction to the domain in which the derivative is  
computed (it may, e.g. be only required in boundary cells, so a  
computation over the whole domain would be a waste of computational  
power. A proper execution mask would be see e.g.   
[GridData.BoundaryCells](https://docs.microsoft.com/en-us/dotnet/api/GridData.BoundaryCells 'GridData.BoundaryCells').)  
<br />  
if null, the computation is carried out in the whole domain.  
  
<a name='BoSSS_Foundation_DGField_DerivativeByFlux(double_BoSSS_Foundation_DGField_int_BoSSS_Foundation_Grid_SubGrid_BoSSS_Foundation_SubGridBoundaryModes)_bndMode'></a>
`bndMode` [SubGridBoundaryModes](SubGridBoundaryModes.md 'BoSSS.Foundation.SubGridBoundaryModes')  
if a sub-grid is provided, this determines how the sub-grid  
boundary should be treated.  
  
### Remarks
The derivative is calculated using Riemann flux functions  
(central difference);<br />  
In comparison to  
[Derivative(double, DGField, int, CellMask)](DGField_Derivative_dlnaJFMvC465rbIw569mAw.md 'BoSSS.Foundation.DGField.Derivative(double, BoSSS.Foundation.DGField, int, BoSSS.Foundation.Grid.CellMask)'), this method  
should be slower, but produce more sane results, especially for  
fields of low polynomial degree (0 or 1);  
