#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Quadrature](BoSSS_Foundation_Quadrature.md 'BoSSS.Foundation.Quadrature')
## EdgeRuleFromCellBoundaryFactory Class
converts a cell boundary quadrature rule into an edge quadrature rule  
```csharp
public class EdgeRuleFromCellBoundaryFactory :
BoSSS.Foundation.Quadrature.IQuadRuleFactory<BoSSS.Foundation.Quadrature.QuadRule>
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; EdgeRuleFromCellBoundaryFactory  

Implements [BoSSS.Foundation.Quadrature.IQuadRuleFactory&lt;](IQuadRuleFactory_TQuadRule_.md 'BoSSS.Foundation.Quadrature.IQuadRuleFactory&lt;TQuadRule&gt;')[QuadRule](QuadRule.md 'BoSSS.Foundation.Quadrature.QuadRule')[&gt;](IQuadRuleFactory_TQuadRule_.md 'BoSSS.Foundation.Quadrature.IQuadRuleFactory&lt;TQuadRule&gt;')  

| Constructors | |
| :--- | :--- |
| [EdgeRuleFromCellBoundaryFactory(GridData, IQuadRuleFactory&lt;CellBoundaryQuadRule&gt;, CellMask)](EdgeRuleFromCellBoundaryFactory__ctor_jspG5eDABHQFdMkLXCGceQ.md 'BoSSS.Foundation.Quadrature.EdgeRuleFromCellBoundaryFactory.EdgeRuleFromCellBoundaryFactory(BoSSS.Foundation.Grid.Classic.GridData, BoSSS.Foundation.Quadrature.IQuadRuleFactory&lt;BoSSS.Foundation.Quadrature.CellBoundaryQuadRule&gt;, BoSSS.Foundation.Grid.CellMask)') | constructor<br/> |

| Properties | |
| :--- | :--- |
| [RefElement](EdgeRuleFromCellBoundaryFactory_RefElement.md 'BoSSS.Foundation.Quadrature.EdgeRuleFromCellBoundaryFactory.RefElement') | the edge simplex<br/> |
| [WeightInbalance](EdgeRuleFromCellBoundaryFactory_WeightInbalance.md 'BoSSS.Foundation.Quadrature.EdgeRuleFromCellBoundaryFactory.WeightInbalance') | total difference between quadrature weights on both sides of an edge<br/> |

| Methods | |
| :--- | :--- |
| [GetCachedRuleOrders()](EdgeRuleFromCellBoundaryFactory_GetCachedRuleOrders().md 'BoSSS.Foundation.Quadrature.EdgeRuleFromCellBoundaryFactory.GetCachedRuleOrders()') | If there are any cached rules, this method returns their order.<br/> |
| [GetQuadRuleSet(ExecutionMask, int)](EdgeRuleFromCellBoundaryFactory_GetQuadRuleSet_qyiQW+zujAGkYuVeERGTRw.md 'BoSSS.Foundation.Quadrature.EdgeRuleFromCellBoundaryFactory.GetQuadRuleSet(BoSSS.Foundation.Grid.ExecutionMask, int)') | produces an edge quadrature rule<br/> |
