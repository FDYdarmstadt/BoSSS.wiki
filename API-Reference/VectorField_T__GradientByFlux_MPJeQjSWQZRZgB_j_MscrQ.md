#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation](BoSSS_Foundation.md 'BoSSS.Foundation').[VectorField&lt;T&gt;](VectorField_T_.md 'BoSSS.Foundation.VectorField&lt;T&gt;')
## VectorField&lt;T&gt;.GradientByFlux(double, DGField, SubGrid, SubGridBoundaryModes) Method
Accumulates the derivative of [f](VectorField_T__GradientByFlux_MPJeQjSWQZRZgB_j_MscrQ.md#BoSSS_Foundation_VectorField_T__GradientByFlux(double_BoSSS_Foundation_DGField_BoSSS_Foundation_Grid_SubGrid_BoSSS_Foundation_SubGridBoundaryModes)_f 'BoSSS.Foundation.VectorField&lt;T&gt;.GradientByFlux(double, BoSSS.Foundation.DGField, BoSSS.Foundation.Grid.SubGrid, BoSSS.Foundation.SubGridBoundaryModes).f') with respect to  
x_i to the i-th component of this vector field by making use of  
[DerivativeByFlux(double, DGField, int, SubGrid, SubGridBoundaryModes)](DGField_DerivativeByFlux_eZe51zEEWLb2c6wGDTQ2zw.md 'BoSSS.Foundation.DGField.DerivativeByFlux(double, BoSSS.Foundation.DGField, int, BoSSS.Foundation.Grid.SubGrid, BoSSS.Foundation.SubGridBoundaryModes)')
```csharp
public void GradientByFlux(double alpha, BoSSS.Foundation.DGField f, BoSSS.Foundation.Grid.SubGrid optionalSubGrid=null, BoSSS.Foundation.SubGridBoundaryModes bndMode=BoSSS.Foundation.SubGridBoundaryModes.OpenBoundary);
```
#### Parameters
<a name='BoSSS_Foundation_VectorField_T__GradientByFlux(double_BoSSS_Foundation_DGField_BoSSS_Foundation_Grid_SubGrid_BoSSS_Foundation_SubGridBoundaryModes)_alpha'></a>
`alpha` [System.Double](https://docs.microsoft.com/en-us/dotnet/api/System.Double 'System.Double')  
  
<a name='BoSSS_Foundation_VectorField_T__GradientByFlux(double_BoSSS_Foundation_DGField_BoSSS_Foundation_Grid_SubGrid_BoSSS_Foundation_SubGridBoundaryModes)_f'></a>
`f` [DGField](DGField.md 'BoSSS.Foundation.DGField')  
  
<a name='BoSSS_Foundation_VectorField_T__GradientByFlux(double_BoSSS_Foundation_DGField_BoSSS_Foundation_Grid_SubGrid_BoSSS_Foundation_SubGridBoundaryModes)_optionalSubGrid'></a>
`optionalSubGrid` [SubGrid](SubGrid.md 'BoSSS.Foundation.Grid.SubGrid')  
An optional restriction to the domain in which the derivative is  
computed (it may, e.g. be only required in boundary cells, so a  
computation over the whole domain would be a waste of computational  
power. A proper execution mask would be see e.g.   
[Grid.GridData.BoundaryCells](https://docs.microsoft.com/en-us/dotnet/api/Grid.GridData.BoundaryCells 'Grid.GridData.BoundaryCells').)  
<br />  
if null, the computation is carried out in the whole domain.  
  
<a name='BoSSS_Foundation_VectorField_T__GradientByFlux(double_BoSSS_Foundation_DGField_BoSSS_Foundation_Grid_SubGrid_BoSSS_Foundation_SubGridBoundaryModes)_bndMode'></a>
`bndMode` [SubGridBoundaryModes](SubGridBoundaryModes.md 'BoSSS.Foundation.SubGridBoundaryModes')  
  
