#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Quadrature](BoSSS_Foundation_Quadrature.md 'BoSSS.Foundation.Quadrature').[QuadratureScheme_Ext](QuadratureScheme_Ext.md 'BoSSS.Foundation.Quadrature.QuadratureScheme_Ext')
## QuadratureScheme_Ext.SaveCompile(CellQuadratureScheme, IGridData, int) Method
Compilation of a cell volume scheme, even if it is null!  
```csharp
public static BoSSS.Foundation.Quadrature.ICompositeQuadRule<BoSSS.Foundation.Quadrature.QuadRule> SaveCompile(this BoSSS.Foundation.Quadrature.CellQuadratureScheme scheme, BoSSS.Foundation.Grid.IGridData g, int order);
```
#### Parameters
<a name='BoSSS_Foundation_Quadrature_QuadratureScheme_Ext_SaveCompile(BoSSS_Foundation_Quadrature_CellQuadratureScheme_BoSSS_Foundation_Grid_IGridData_int)_scheme'></a>
`scheme` [CellQuadratureScheme](CellQuadratureScheme.md 'BoSSS.Foundation.Quadrature.CellQuadratureScheme')  
  
<a name='BoSSS_Foundation_Quadrature_QuadratureScheme_Ext_SaveCompile(BoSSS_Foundation_Quadrature_CellQuadratureScheme_BoSSS_Foundation_Grid_IGridData_int)_g'></a>
`g` [IGridData](IGridData.md 'BoSSS.Foundation.Grid.IGridData')  
  
<a name='BoSSS_Foundation_Quadrature_QuadratureScheme_Ext_SaveCompile(BoSSS_Foundation_Quadrature_CellQuadratureScheme_BoSSS_Foundation_Grid_IGridData_int)_order'></a>
`order` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
#### Returns
[BoSSS.Foundation.Quadrature.ICompositeQuadRule&lt;](ICompositeQuadRule_TQuadRule_.md 'BoSSS.Foundation.Quadrature.ICompositeQuadRule&lt;TQuadRule&gt;')[QuadRule](QuadRule.md 'BoSSS.Foundation.Quadrature.QuadRule')[&gt;](ICompositeQuadRule_TQuadRule_.md 'BoSSS.Foundation.Quadrature.ICompositeQuadRule&lt;TQuadRule&gt;')  
