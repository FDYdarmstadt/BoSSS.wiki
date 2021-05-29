#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Quadrature](BoSSS_Foundation_Quadrature.md 'BoSSS.Foundation.Quadrature').[QuadratureScheme_Ext](QuadratureScheme_Ext.md 'BoSSS.Foundation.Quadrature.QuadratureScheme_Ext')
## QuadratureScheme_Ext.AddFixedOrderRules(CellQuadratureScheme, IGridData, int) Method
adds rules with fixed quadrature order to the quadrature scheme [scheme](QuadratureScheme_Ext_AddFixedOrderRules_xRUCMfPmEUX5Zj+4iDeEvA.md#BoSSS_Foundation_Quadrature_QuadratureScheme_Ext_AddFixedOrderRules(BoSSS_Foundation_Quadrature_CellQuadratureScheme_BoSSS_Foundation_Grid_IGridData_int)_scheme 'BoSSS.Foundation.Quadrature.QuadratureScheme_Ext.AddFixedOrderRules(BoSSS.Foundation.Quadrature.CellQuadratureScheme, BoSSS.Foundation.Grid.IGridData, int).scheme');  
this can be used to explicitly specify the quadrature order, the choice of the order during the compilation of the scheme  
(see [Compile(IGridData, int)](QuadratureScheme_TQuadRule_TDomain__Compile_ldleghGEu3N2OImHVXIFYg.md 'BoSSS.Foundation.Quadrature.QuadratureScheme&lt;TQuadRule,TDomain&gt;.Compile(BoSSS.Foundation.Grid.IGridData, int)')) will have no effect.  
```csharp
public static BoSSS.Foundation.Quadrature.CellQuadratureScheme AddFixedOrderRules(this BoSSS.Foundation.Quadrature.CellQuadratureScheme scheme, BoSSS.Foundation.Grid.IGridData GridDat, int order);
```
#### Parameters
<a name='BoSSS_Foundation_Quadrature_QuadratureScheme_Ext_AddFixedOrderRules(BoSSS_Foundation_Quadrature_CellQuadratureScheme_BoSSS_Foundation_Grid_IGridData_int)_scheme'></a>
`scheme` [CellQuadratureScheme](CellQuadratureScheme.md 'BoSSS.Foundation.Quadrature.CellQuadratureScheme')  
  
<a name='BoSSS_Foundation_Quadrature_QuadratureScheme_Ext_AddFixedOrderRules(BoSSS_Foundation_Quadrature_CellQuadratureScheme_BoSSS_Foundation_Grid_IGridData_int)_GridDat'></a>
`GridDat` [IGridData](IGridData.md 'BoSSS.Foundation.Grid.IGridData')  
  
<a name='BoSSS_Foundation_Quadrature_QuadratureScheme_Ext_AddFixedOrderRules(BoSSS_Foundation_Quadrature_CellQuadratureScheme_BoSSS_Foundation_Grid_IGridData_int)_order'></a>
`order` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
#### Returns
[CellQuadratureScheme](CellQuadratureScheme.md 'BoSSS.Foundation.Quadrature.CellQuadratureScheme')  
