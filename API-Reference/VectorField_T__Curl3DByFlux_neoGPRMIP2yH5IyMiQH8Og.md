#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation](BoSSS_Foundation.md 'BoSSS.Foundation').[VectorField&lt;T&gt;](VectorField_T_.md 'BoSSS.Foundation.VectorField&lt;T&gt;')
## VectorField&lt;T&gt;.Curl3DByFlux(double, VectorField&lt;T&gt;, SubGrid, SubGridBoundaryModes) Method
accumulates the curl of 3D DG vector field [vec](VectorField_T__Curl3DByFlux_neoGPRMIP2yH5IyMiQH8Og.md#BoSSS_Foundation_VectorField_T__Curl3DByFlux(double_BoSSS_Foundation_VectorField_T__BoSSS_Foundation_Grid_SubGrid_BoSSS_Foundation_SubGridBoundaryModes)_vec 'BoSSS.Foundation.VectorField&lt;T&gt;.Curl3DByFlux(double, BoSSS.Foundation.VectorField&lt;T&gt;, BoSSS.Foundation.Grid.SubGrid, BoSSS.Foundation.SubGridBoundaryModes).vec')   
times [alpha](VectorField_T__Curl3DByFlux_neoGPRMIP2yH5IyMiQH8Og.md#BoSSS_Foundation_VectorField_T__Curl3DByFlux(double_BoSSS_Foundation_VectorField_T__BoSSS_Foundation_Grid_SubGrid_BoSSS_Foundation_SubGridBoundaryModes)_alpha 'BoSSS.Foundation.VectorField&lt;T&gt;.Curl3DByFlux(double, BoSSS.Foundation.VectorField&lt;T&gt;, BoSSS.Foundation.Grid.SubGrid, BoSSS.Foundation.SubGridBoundaryModes).alpha')  
to this vector field, i.e. <br />  
this = this + [alpha](VectorField_T__Curl3DByFlux_neoGPRMIP2yH5IyMiQH8Og.md#BoSSS_Foundation_VectorField_T__Curl3DByFlux(double_BoSSS_Foundation_VectorField_T__BoSSS_Foundation_Grid_SubGrid_BoSSS_Foundation_SubGridBoundaryModes)_alpha 'BoSSS.Foundation.VectorField&lt;T&gt;.Curl3DByFlux(double, BoSSS.Foundation.VectorField&lt;T&gt;, BoSSS.Foundation.Grid.SubGrid, BoSSS.Foundation.SubGridBoundaryModes).alpha')* Curl([vec](VectorField_T__Curl3DByFlux_neoGPRMIP2yH5IyMiQH8Og.md#BoSSS_Foundation_VectorField_T__Curl3DByFlux(double_BoSSS_Foundation_VectorField_T__BoSSS_Foundation_Grid_SubGrid_BoSSS_Foundation_SubGridBoundaryModes)_vec 'BoSSS.Foundation.VectorField&lt;T&gt;.Curl3DByFlux(double, BoSSS.Foundation.VectorField&lt;T&gt;, BoSSS.Foundation.Grid.SubGrid, BoSSS.Foundation.SubGridBoundaryModes).vec'))  
```csharp
public void Curl3DByFlux(double alpha, BoSSS.Foundation.VectorField<T> vec, BoSSS.Foundation.Grid.SubGrid optionalSubGrid=null, BoSSS.Foundation.SubGridBoundaryModes bndMode=BoSSS.Foundation.SubGridBoundaryModes.OpenBoundary);
```
#### Parameters
<a name='BoSSS_Foundation_VectorField_T__Curl3DByFlux(double_BoSSS_Foundation_VectorField_T__BoSSS_Foundation_Grid_SubGrid_BoSSS_Foundation_SubGridBoundaryModes)_alpha'></a>
`alpha` [System.Double](https://docs.microsoft.com/en-us/dotnet/api/System.Double 'System.Double')  
  
<a name='BoSSS_Foundation_VectorField_T__Curl3DByFlux(double_BoSSS_Foundation_VectorField_T__BoSSS_Foundation_Grid_SubGrid_BoSSS_Foundation_SubGridBoundaryModes)_vec'></a>
`vec` [BoSSS.Foundation.VectorField&lt;](VectorField_T_.md 'BoSSS.Foundation.VectorField&lt;T&gt;')[T](VectorField_T_.md#BoSSS_Foundation_VectorField_T__T 'BoSSS.Foundation.VectorField&lt;T&gt;.T')[&gt;](VectorField_T_.md 'BoSSS.Foundation.VectorField&lt;T&gt;')  
  
<a name='BoSSS_Foundation_VectorField_T__Curl3DByFlux(double_BoSSS_Foundation_VectorField_T__BoSSS_Foundation_Grid_SubGrid_BoSSS_Foundation_SubGridBoundaryModes)_optionalSubGrid'></a>
`optionalSubGrid` [SubGrid](SubGrid.md 'BoSSS.Foundation.Grid.SubGrid')  
An optional restriction to the domain in which the derivative is  
computed (it may, e.g. be only required in boundary cells, so a  
computation over the whole domain would be a waste of computational  
power. A proper execution mask would be see e.g.   
[Grid.GridData.BoundaryCells](https://docs.microsoft.com/en-us/dotnet/api/Grid.GridData.BoundaryCells 'Grid.GridData.BoundaryCells').)  
<br /> if null, the computation is carried out in the whole domain.  
  
<a name='BoSSS_Foundation_VectorField_T__Curl3DByFlux(double_BoSSS_Foundation_VectorField_T__BoSSS_Foundation_Grid_SubGrid_BoSSS_Foundation_SubGridBoundaryModes)_bndMode'></a>
`bndMode` [SubGridBoundaryModes](SubGridBoundaryModes.md 'BoSSS.Foundation.SubGridBoundaryModes')  
  
### Remarks
This method is based on  
[DerivativeByFlux(double, DGField, int, SubGrid, SubGridBoundaryModes)](DGField_DerivativeByFlux_eZe51zEEWLb2c6wGDTQ2zw.md 'BoSSS.Foundation.DGField.DerivativeByFlux(double, BoSSS.Foundation.DGField, int, BoSSS.Foundation.Grid.SubGrid, BoSSS.Foundation.SubGridBoundaryModes)'),  
i.e. it calculates derivatives by central-difference fluxes;  
