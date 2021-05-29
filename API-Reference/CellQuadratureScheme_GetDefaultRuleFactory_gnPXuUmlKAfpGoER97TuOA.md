#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Quadrature](BoSSS_Foundation_Quadrature.md 'BoSSS.Foundation.Quadrature').[CellQuadratureScheme](CellQuadratureScheme.md 'BoSSS.Foundation.Quadrature.CellQuadratureScheme')
## CellQuadratureScheme.GetDefaultRuleFactory(IGridData, RefElement) Method
[StandardQuadRuleFactory](StandardQuadRuleFactory.md 'BoSSS.Foundation.Quadrature.StandardQuadRuleFactory')
```csharp
protected override BoSSS.Foundation.Quadrature.IQuadRuleFactory<BoSSS.Foundation.Quadrature.QuadRule> GetDefaultRuleFactory(BoSSS.Foundation.Grid.IGridData gridData, BoSSS.Foundation.Grid.RefElements.RefElement elem);
```
#### Parameters
<a name='BoSSS_Foundation_Quadrature_CellQuadratureScheme_GetDefaultRuleFactory(BoSSS_Foundation_Grid_IGridData_BoSSS_Foundation_Grid_RefElements_RefElement)_gridData'></a>
`gridData` [IGridData](IGridData.md 'BoSSS.Foundation.Grid.IGridData')  
[GetDefaultRuleFactory(IGridData, RefElement)](QuadratureScheme_TQuadRule_TDomain__GetDefaultRuleFactory_B7QnHNFLTyi+GyFOWoHCUA.md 'BoSSS.Foundation.Quadrature.QuadratureScheme&lt;TQuadRule,TDomain&gt;.GetDefaultRuleFactory(BoSSS.Foundation.Grid.IGridData, BoSSS.Foundation.Grid.RefElements.RefElement)')
  
<a name='BoSSS_Foundation_Quadrature_CellQuadratureScheme_GetDefaultRuleFactory(BoSSS_Foundation_Grid_IGridData_BoSSS_Foundation_Grid_RefElements_RefElement)_elem'></a>
`elem` [RefElement](RefElement.md 'BoSSS.Foundation.Grid.RefElements.RefElement')  
reference element, must be one of [BoSSS.Foundation.Grid.GridCommons.RefElements](https://docs.microsoft.com/en-us/dotnet/api/BoSSS.Foundation.Grid.GridCommons.RefElements 'BoSSS.Foundation.Grid.GridCommons.RefElements')
  
#### Returns
[BoSSS.Foundation.Quadrature.IQuadRuleFactory&lt;](IQuadRuleFactory_TQuadRule_.md 'BoSSS.Foundation.Quadrature.IQuadRuleFactory&lt;TQuadRule&gt;')[QuadRule](QuadRule.md 'BoSSS.Foundation.Quadrature.QuadRule')[&gt;](IQuadRuleFactory_TQuadRule_.md 'BoSSS.Foundation.Quadrature.IQuadRuleFactory&lt;TQuadRule&gt;')  
An instance of [StandardQuadRuleFactory](StandardQuadRuleFactory.md 'BoSSS.Foundation.Quadrature.StandardQuadRuleFactory') for the volume  
simplex.  
