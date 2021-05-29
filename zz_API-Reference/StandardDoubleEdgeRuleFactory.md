#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Quadrature](BoSSS_Foundation_Quadrature.md 'BoSSS.Foundation.Quadrature')
## StandardDoubleEdgeRuleFactory Class
a double-edge-quadrature [DoubleEdgeQuadrature](DoubleEdgeQuadrature.md 'BoSSS.Foundation.Quadrature.DoubleEdgeQuadrature') which uses the same rule for all edges.  
```csharp
public class StandardDoubleEdgeRuleFactory :
BoSSS.Foundation.Quadrature.IQuadRuleFactory<BoSSS.Foundation.Quadrature.DoubleEdgeQuadRule>
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; StandardDoubleEdgeRuleFactory  

Implements [BoSSS.Foundation.Quadrature.IQuadRuleFactory&lt;](IQuadRuleFactory_TQuadRule_.md 'BoSSS.Foundation.Quadrature.IQuadRuleFactory&lt;TQuadRule&gt;')[DoubleEdgeQuadRule](DoubleEdgeQuadRule.md 'BoSSS.Foundation.Quadrature.DoubleEdgeQuadRule')[&gt;](IQuadRuleFactory_TQuadRule_.md 'BoSSS.Foundation.Quadrature.IQuadRuleFactory&lt;TQuadRule&gt;')  

| Constructors | |
| :--- | :--- |
| [StandardDoubleEdgeRuleFactory(IGridData, RefElement)](StandardDoubleEdgeRuleFactory__ctor_MeIWHGQ0E4yZXe8WYcnVpw.md 'BoSSS.Foundation.Quadrature.StandardDoubleEdgeRuleFactory.StandardDoubleEdgeRuleFactory(BoSSS.Foundation.Grid.IGridData, BoSSS.Foundation.Grid.RefElements.RefElement)') | ctor.<br/> |

| Properties | |
| :--- | :--- |
| [RefElement](StandardDoubleEdgeRuleFactory_RefElement.md 'BoSSS.Foundation.Quadrature.StandardDoubleEdgeRuleFactory.RefElement') | the edge simplex of the grid<br/> |

| Methods | |
| :--- | :--- |
| [GetCachedRuleOrders()](StandardDoubleEdgeRuleFactory_GetCachedRuleOrders().md 'BoSSS.Foundation.Quadrature.StandardDoubleEdgeRuleFactory.GetCachedRuleOrders()') | If there are any cached rules, this method returns their order.<br/> |
| [GetQuadRuleSet(ExecutionMask, int)](StandardDoubleEdgeRuleFactory_GetQuadRuleSet_B6h9ewNGlMtF0br0Wc0SHg.md 'BoSSS.Foundation.Quadrature.StandardDoubleEdgeRuleFactory.GetQuadRuleSet(BoSSS.Foundation.Grid.ExecutionMask, int)') | construction of the quadrature rule.<br/> |
