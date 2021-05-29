#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Quadrature](BoSSS_Foundation_Quadrature.md 'BoSSS.Foundation.Quadrature').[CellBoundaryQuadratureScheme](CellBoundaryQuadratureScheme.md 'BoSSS.Foundation.Quadrature.CellBoundaryQuadratureScheme')
## CellBoundaryQuadratureScheme.GetDefaultRuleFactory(IGridData, RefElement) Method
[CellBoundaryFromEdgeRuleFactory&lt;T&gt;](CellBoundaryFromEdgeRuleFactory_T_.md 'BoSSS.Foundation.Quadrature.CellBoundaryFromEdgeRuleFactory&lt;T&gt;')
```csharp
protected override BoSSS.Foundation.Quadrature.IQuadRuleFactory<BoSSS.Foundation.Quadrature.CellBoundaryQuadRule> GetDefaultRuleFactory(BoSSS.Foundation.Grid.IGridData gridData, BoSSS.Foundation.Grid.RefElements.RefElement elem);
```
#### Parameters
<a name='BoSSS_Foundation_Quadrature_CellBoundaryQuadratureScheme_GetDefaultRuleFactory(BoSSS_Foundation_Grid_IGridData_BoSSS_Foundation_Grid_RefElements_RefElement)_gridData'></a>
`gridData` [IGridData](IGridData.md 'BoSSS.Foundation.Grid.IGridData')  
[GetDefaultRuleFactory(IGridData, RefElement)](QuadratureScheme_TQuadRule_TDomain__GetDefaultRuleFactory_B7QnHNFLTyi+GyFOWoHCUA.md 'BoSSS.Foundation.Quadrature.QuadratureScheme&lt;TQuadRule,TDomain&gt;.GetDefaultRuleFactory(BoSSS.Foundation.Grid.IGridData, BoSSS.Foundation.Grid.RefElements.RefElement)')
  
<a name='BoSSS_Foundation_Quadrature_CellBoundaryQuadratureScheme_GetDefaultRuleFactory(BoSSS_Foundation_Grid_IGridData_BoSSS_Foundation_Grid_RefElements_RefElement)_elem'></a>
`elem` [RefElement](RefElement.md 'BoSSS.Foundation.Grid.RefElements.RefElement')  
reference element, must be one of [BoSSS.Foundation.Grid.GridCommons.RefElements](https://docs.microsoft.com/en-us/dotnet/api/BoSSS.Foundation.Grid.GridCommons.RefElements 'BoSSS.Foundation.Grid.GridCommons.RefElements')
  
#### Returns
[BoSSS.Foundation.Quadrature.IQuadRuleFactory&lt;](IQuadRuleFactory_TQuadRule_.md 'BoSSS.Foundation.Quadrature.IQuadRuleFactory&lt;TQuadRule&gt;')[CellBoundaryQuadRule](CellBoundaryQuadRule.md 'BoSSS.Foundation.Quadrature.CellBoundaryQuadRule')[&gt;](IQuadRuleFactory_TQuadRule_.md 'BoSSS.Foundation.Quadrature.IQuadRuleFactory&lt;TQuadRule&gt;')  
An instance of [CellBoundaryFromEdgeRuleFactory&lt;T&gt;](CellBoundaryFromEdgeRuleFactory_T_.md 'BoSSS.Foundation.Quadrature.CellBoundaryFromEdgeRuleFactory&lt;T&gt;')  
based on a [StandardQuadRuleFactory](StandardQuadRuleFactory.md 'BoSSS.Foundation.Quadrature.StandardQuadRuleFactory') for the edge  
simplex.  
