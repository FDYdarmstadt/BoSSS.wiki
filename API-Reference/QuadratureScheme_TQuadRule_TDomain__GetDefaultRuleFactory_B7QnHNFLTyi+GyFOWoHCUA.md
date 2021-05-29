#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Quadrature](BoSSS_Foundation_Quadrature.md 'BoSSS.Foundation.Quadrature').[QuadratureScheme&lt;TQuadRule,TDomain&gt;](QuadratureScheme_TQuadRule_TDomain_.md 'BoSSS.Foundation.Quadrature.QuadratureScheme&lt;TQuadRule,TDomain&gt;')
## QuadratureScheme&lt;TQuadRule,TDomain&gt;.GetDefaultRuleFactory(IGridData, RefElement) Method
Implement this method by returning a default factory that should  
be valid in the standard case (e.g., that returns Gauss rules for  
the reference element [elem](QuadratureScheme_TQuadRule_TDomain__GetDefaultRuleFactory_B7QnHNFLTyi+GyFOWoHCUA.md#BoSSS_Foundation_Quadrature_QuadratureScheme_TQuadRule_TDomain__GetDefaultRuleFactory(BoSSS_Foundation_Grid_IGridData_BoSSS_Foundation_Grid_RefElements_RefElement)_elem 'BoSSS.Foundation.Quadrature.QuadratureScheme&lt;TQuadRule,TDomain&gt;.GetDefaultRuleFactory(BoSSS.Foundation.Grid.IGridData, BoSSS.Foundation.Grid.RefElements.RefElement).elem'))  
```csharp
protected abstract BoSSS.Foundation.Quadrature.IQuadRuleFactory<TQuadRule> GetDefaultRuleFactory(BoSSS.Foundation.Grid.IGridData gridData, BoSSS.Foundation.Grid.RefElements.RefElement elem);
```
#### Parameters
<a name='BoSSS_Foundation_Quadrature_QuadratureScheme_TQuadRule_TDomain__GetDefaultRuleFactory(BoSSS_Foundation_Grid_IGridData_BoSSS_Foundation_Grid_RefElements_RefElement)_gridData'></a>
`gridData` [IGridData](IGridData.md 'BoSSS.Foundation.Grid.IGridData')  
Information about the grid.  
  
<a name='BoSSS_Foundation_Quadrature_QuadratureScheme_TQuadRule_TDomain__GetDefaultRuleFactory(BoSSS_Foundation_Grid_IGridData_BoSSS_Foundation_Grid_RefElements_RefElement)_elem'></a>
`elem` [RefElement](RefElement.md 'BoSSS.Foundation.Grid.RefElements.RefElement')  
reference element  
  
#### Returns
[BoSSS.Foundation.Quadrature.IQuadRuleFactory&lt;](IQuadRuleFactory_TQuadRule_.md 'BoSSS.Foundation.Quadrature.IQuadRuleFactory&lt;TQuadRule&gt;')[TQuadRule](QuadratureScheme_TQuadRule_TDomain_.md#BoSSS_Foundation_Quadrature_QuadratureScheme_TQuadRule_TDomain__TQuadRule 'BoSSS.Foundation.Quadrature.QuadratureScheme&lt;TQuadRule,TDomain&gt;.TQuadRule')[&gt;](IQuadRuleFactory_TQuadRule_.md 'BoSSS.Foundation.Quadrature.IQuadRuleFactory&lt;TQuadRule&gt;')  
A default quadrature rules factory.  
