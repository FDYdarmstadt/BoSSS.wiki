#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation](BoSSS_Foundation.md 'BoSSS.Foundation').[DGField](DGField.md 'BoSSS.Foundation.DGField')
## DGField.DivergenceByFlux&lt;T&gt;(double, VectorField&lt;T&gt;, SubGrid, SubGridBoundaryModes) Method
accumulates the divergence of vector field [vec](DGField_DivergenceByFlux_enAHBbzUiEQrvdSvoQiABw.md#BoSSS_Foundation_DGField_DivergenceByFlux_T_(double_BoSSS_Foundation_VectorField_T__BoSSS_Foundation_Grid_SubGrid_BoSSS_Foundation_SubGridBoundaryModes)_vec 'BoSSS.Foundation.DGField.DivergenceByFlux&lt;T&gt;(double, BoSSS.Foundation.VectorField&lt;T&gt;, BoSSS.Foundation.Grid.SubGrid, BoSSS.Foundation.SubGridBoundaryModes).vec')  
times [alpha](DGField_DivergenceByFlux_enAHBbzUiEQrvdSvoQiABw.md#BoSSS_Foundation_DGField_DivergenceByFlux_T_(double_BoSSS_Foundation_VectorField_T__BoSSS_Foundation_Grid_SubGrid_BoSSS_Foundation_SubGridBoundaryModes)_alpha 'BoSSS.Foundation.DGField.DivergenceByFlux&lt;T&gt;(double, BoSSS.Foundation.VectorField&lt;T&gt;, BoSSS.Foundation.Grid.SubGrid, BoSSS.Foundation.SubGridBoundaryModes).alpha')  
to this field.  
```csharp
public void DivergenceByFlux<T>(double alpha, BoSSS.Foundation.VectorField<T> vec, BoSSS.Foundation.Grid.SubGrid optionalSubGrid=null, BoSSS.Foundation.SubGridBoundaryModes bndMode=BoSSS.Foundation.SubGridBoundaryModes.OpenBoundary)
    where T : BoSSS.Foundation.DGField;
```
#### Type parameters
<a name='BoSSS_Foundation_DGField_DivergenceByFlux_T_(double_BoSSS_Foundation_VectorField_T__BoSSS_Foundation_Grid_SubGrid_BoSSS_Foundation_SubGridBoundaryModes)_T'></a>
`T`  
  
#### Parameters
<a name='BoSSS_Foundation_DGField_DivergenceByFlux_T_(double_BoSSS_Foundation_VectorField_T__BoSSS_Foundation_Grid_SubGrid_BoSSS_Foundation_SubGridBoundaryModes)_alpha'></a>
`alpha` [System.Double](https://docs.microsoft.com/en-us/dotnet/api/System.Double 'System.Double')  
  
<a name='BoSSS_Foundation_DGField_DivergenceByFlux_T_(double_BoSSS_Foundation_VectorField_T__BoSSS_Foundation_Grid_SubGrid_BoSSS_Foundation_SubGridBoundaryModes)_vec'></a>
`vec` [BoSSS.Foundation.VectorField&lt;](VectorField_T_.md 'BoSSS.Foundation.VectorField&lt;T&gt;')[T](DGField_DivergenceByFlux_enAHBbzUiEQrvdSvoQiABw.md#BoSSS_Foundation_DGField_DivergenceByFlux_T_(double_BoSSS_Foundation_VectorField_T__BoSSS_Foundation_Grid_SubGrid_BoSSS_Foundation_SubGridBoundaryModes)_T 'BoSSS.Foundation.DGField.DivergenceByFlux&lt;T&gt;(double, BoSSS.Foundation.VectorField&lt;T&gt;, BoSSS.Foundation.Grid.SubGrid, BoSSS.Foundation.SubGridBoundaryModes).T')[&gt;](VectorField_T_.md 'BoSSS.Foundation.VectorField&lt;T&gt;')  
  
<a name='BoSSS_Foundation_DGField_DivergenceByFlux_T_(double_BoSSS_Foundation_VectorField_T__BoSSS_Foundation_Grid_SubGrid_BoSSS_Foundation_SubGridBoundaryModes)_optionalSubGrid'></a>
`optionalSubGrid` [SubGrid](SubGrid.md 'BoSSS.Foundation.Grid.SubGrid')  
  
<a name='BoSSS_Foundation_DGField_DivergenceByFlux_T_(double_BoSSS_Foundation_VectorField_T__BoSSS_Foundation_Grid_SubGrid_BoSSS_Foundation_SubGridBoundaryModes)_bndMode'></a>
`bndMode` [SubGridBoundaryModes](SubGridBoundaryModes.md 'BoSSS.Foundation.SubGridBoundaryModes')  
  
### Remarks
This method is based on [DerivativeByFlux(double, DGField, int, SubGrid, SubGridBoundaryModes)](DGField_DerivativeByFlux_eZe51zEEWLb2c6wGDTQ2zw.md 'BoSSS.Foundation.DGField.DerivativeByFlux(double, BoSSS.Foundation.DGField, int, BoSSS.Foundation.Grid.SubGrid, BoSSS.Foundation.SubGridBoundaryModes)');  
