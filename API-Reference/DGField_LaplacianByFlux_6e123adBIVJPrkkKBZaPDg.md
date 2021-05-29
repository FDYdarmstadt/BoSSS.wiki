#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation](BoSSS_Foundation.md 'BoSSS.Foundation').[DGField](DGField.md 'BoSSS.Foundation.DGField')
## DGField.LaplacianByFlux(double, DGField, DGField, SubGrid, SubGridBoundaryModes, SubGridBoundaryModes) Method
accumulates the Laplacian of field [f](DGField_LaplacianByFlux_6e123adBIVJPrkkKBZaPDg.md#BoSSS_Foundation_DGField_LaplacianByFlux(double_BoSSS_Foundation_DGField_BoSSS_Foundation_DGField_BoSSS_Foundation_Grid_SubGrid_BoSSS_Foundation_SubGridBoundaryModes_BoSSS_Foundation_SubGridBoundaryModes)_f 'BoSSS.Foundation.DGField.LaplacianByFlux(double, BoSSS.Foundation.DGField, BoSSS.Foundation.DGField, BoSSS.Foundation.Grid.SubGrid, BoSSS.Foundation.SubGridBoundaryModes, BoSSS.Foundation.SubGridBoundaryModes).f') times  
[alpha](DGField_LaplacianByFlux_6e123adBIVJPrkkKBZaPDg.md#BoSSS_Foundation_DGField_LaplacianByFlux(double_BoSSS_Foundation_DGField_BoSSS_Foundation_DGField_BoSSS_Foundation_Grid_SubGrid_BoSSS_Foundation_SubGridBoundaryModes_BoSSS_Foundation_SubGridBoundaryModes)_alpha 'BoSSS.Foundation.DGField.LaplacianByFlux(double, BoSSS.Foundation.DGField, BoSSS.Foundation.DGField, BoSSS.Foundation.Grid.SubGrid, BoSSS.Foundation.SubGridBoundaryModes, BoSSS.Foundation.SubGridBoundaryModes).alpha') to this field.  
```csharp
public virtual void LaplacianByFlux(double alpha, BoSSS.Foundation.DGField f, BoSSS.Foundation.DGField tmp=null, BoSSS.Foundation.Grid.SubGrid optionalSubGrid=null, BoSSS.Foundation.SubGridBoundaryModes bndMode_1stDeriv=BoSSS.Foundation.SubGridBoundaryModes.OpenBoundary, BoSSS.Foundation.SubGridBoundaryModes bndMode_2ndDeriv=BoSSS.Foundation.SubGridBoundaryModes.OpenBoundary);
```
#### Parameters
<a name='BoSSS_Foundation_DGField_LaplacianByFlux(double_BoSSS_Foundation_DGField_BoSSS_Foundation_DGField_BoSSS_Foundation_Grid_SubGrid_BoSSS_Foundation_SubGridBoundaryModes_BoSSS_Foundation_SubGridBoundaryModes)_alpha'></a>
`alpha` [System.Double](https://docs.microsoft.com/en-us/dotnet/api/System.Double 'System.Double')  
  
<a name='BoSSS_Foundation_DGField_LaplacianByFlux(double_BoSSS_Foundation_DGField_BoSSS_Foundation_DGField_BoSSS_Foundation_Grid_SubGrid_BoSSS_Foundation_SubGridBoundaryModes_BoSSS_Foundation_SubGridBoundaryModes)_f'></a>
`f` [DGField](DGField.md 'BoSSS.Foundation.DGField')  
  
<a name='BoSSS_Foundation_DGField_LaplacianByFlux(double_BoSSS_Foundation_DGField_BoSSS_Foundation_DGField_BoSSS_Foundation_Grid_SubGrid_BoSSS_Foundation_SubGridBoundaryModes_BoSSS_Foundation_SubGridBoundaryModes)_tmp'></a>
`tmp` [DGField](DGField.md 'BoSSS.Foundation.DGField')  
temporary storage needed for the 1st derivatives of  
[f](DGField_LaplacianByFlux_6e123adBIVJPrkkKBZaPDg.md#BoSSS_Foundation_DGField_LaplacianByFlux(double_BoSSS_Foundation_DGField_BoSSS_Foundation_DGField_BoSSS_Foundation_Grid_SubGrid_BoSSS_Foundation_SubGridBoundaryModes_BoSSS_Foundation_SubGridBoundaryModes)_f 'BoSSS.Foundation.DGField.LaplacianByFlux(double, BoSSS.Foundation.DGField, BoSSS.Foundation.DGField, BoSSS.Foundation.Grid.SubGrid, BoSSS.Foundation.SubGridBoundaryModes, BoSSS.Foundation.SubGridBoundaryModes).f'); If null, a clone of [f](DGField_LaplacianByFlux_6e123adBIVJPrkkKBZaPDg.md#BoSSS_Foundation_DGField_LaplacianByFlux(double_BoSSS_Foundation_DGField_BoSSS_Foundation_DGField_BoSSS_Foundation_Grid_SubGrid_BoSSS_Foundation_SubGridBoundaryModes_BoSSS_Foundation_SubGridBoundaryModes)_f 'BoSSS.Foundation.DGField.LaplacianByFlux(double, BoSSS.Foundation.DGField, BoSSS.Foundation.DGField, BoSSS.Foundation.Grid.SubGrid, BoSSS.Foundation.SubGridBoundaryModes, BoSSS.Foundation.SubGridBoundaryModes).f')  
is taken.  
  
<a name='BoSSS_Foundation_DGField_LaplacianByFlux(double_BoSSS_Foundation_DGField_BoSSS_Foundation_DGField_BoSSS_Foundation_Grid_SubGrid_BoSSS_Foundation_SubGridBoundaryModes_BoSSS_Foundation_SubGridBoundaryModes)_optionalSubGrid'></a>
`optionalSubGrid` [SubGrid](SubGrid.md 'BoSSS.Foundation.Grid.SubGrid')  
An optional restriction to the domain in which the derivative is  
computed (it may, e.g. be only required in boundary cells, so a  
computation over the whole domain would be a waste of computational  
power. A proper execution mask would be see e.g.   
[GridData.BoundaryCells](https://docs.microsoft.com/en-us/dotnet/api/GridData.BoundaryCells 'GridData.BoundaryCells').)  
<br />  
if null, the computation is carried out in the whole domain.  
  
<a name='BoSSS_Foundation_DGField_LaplacianByFlux(double_BoSSS_Foundation_DGField_BoSSS_Foundation_DGField_BoSSS_Foundation_Grid_SubGrid_BoSSS_Foundation_SubGridBoundaryModes_BoSSS_Foundation_SubGridBoundaryModes)_bndMode_1stDeriv'></a>
`bndMode_1stDeriv` [SubGridBoundaryModes](SubGridBoundaryModes.md 'BoSSS.Foundation.SubGridBoundaryModes')  
  
<a name='BoSSS_Foundation_DGField_LaplacianByFlux(double_BoSSS_Foundation_DGField_BoSSS_Foundation_DGField_BoSSS_Foundation_Grid_SubGrid_BoSSS_Foundation_SubGridBoundaryModes_BoSSS_Foundation_SubGridBoundaryModes)_bndMode_2ndDeriv'></a>
`bndMode_2ndDeriv` [SubGridBoundaryModes](SubGridBoundaryModes.md 'BoSSS.Foundation.SubGridBoundaryModes')  
  
### Remarks
This method is based on [DerivativeByFlux(double, DGField, int, SubGrid, SubGridBoundaryModes)](DGField_DerivativeByFlux_eZe51zEEWLb2c6wGDTQ2zw.md 'BoSSS.Foundation.DGField.DerivativeByFlux(double, BoSSS.Foundation.DGField, int, BoSSS.Foundation.Grid.SubGrid, BoSSS.Foundation.SubGridBoundaryModes)'),  
i.e. it calculates derivatives by central-difference fluxes;<br />  
Note that of the Laplacian requires the allocation of a temporary DG field.  
