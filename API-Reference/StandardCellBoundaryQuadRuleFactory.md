#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Quadrature](BoSSS_Foundation_Quadrature.md 'BoSSS.Foundation.Quadrature')
## StandardCellBoundaryQuadRuleFactory Class
Standard quad rule factory that constructs quadrature rules that are  
suitable for continuous integrands.  
```csharp
public class StandardCellBoundaryQuadRuleFactory :
BoSSS.Foundation.Quadrature.IQuadRuleFactory<BoSSS.Foundation.Quadrature.CellBoundaryQuadRule>
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; StandardCellBoundaryQuadRuleFactory  

Implements [BoSSS.Foundation.Quadrature.IQuadRuleFactory&lt;](IQuadRuleFactory_TQuadRule_.md 'BoSSS.Foundation.Quadrature.IQuadRuleFactory&lt;TQuadRule&gt;')[CellBoundaryQuadRule](CellBoundaryQuadRule.md 'BoSSS.Foundation.Quadrature.CellBoundaryQuadRule')[&gt;](IQuadRuleFactory_TQuadRule_.md 'BoSSS.Foundation.Quadrature.IQuadRuleFactory&lt;TQuadRule&gt;')  

| Constructors | |
| :--- | :--- |
| [StandardCellBoundaryQuadRuleFactory(RefElement)](StandardCellBoundaryQuadRuleFactory__ctor_2j8PbQevyX3zB7TOMFtwJA.md 'BoSSS.Foundation.Quadrature.StandardCellBoundaryQuadRuleFactory.StandardCellBoundaryQuadRuleFactory(BoSSS.Foundation.Grid.RefElements.RefElement)') | Constructs a new factory for the given simplex.<br/> |

| Properties | |
| :--- | :--- |
| [RefElement](StandardCellBoundaryQuadRuleFactory_RefElement.md 'BoSSS.Foundation.Quadrature.StandardCellBoundaryQuadRuleFactory.RefElement') | [RefElement](IQuadRuleFactory_TQuadRule__RefElement.md 'BoSSS.Foundation.Quadrature.IQuadRuleFactory&lt;TQuadRule&gt;.RefElement') |

| Methods | |
| :--- | :--- |
| [GetCachedRuleOrders()](StandardCellBoundaryQuadRuleFactory_GetCachedRuleOrders().md 'BoSSS.Foundation.Quadrature.StandardCellBoundaryQuadRuleFactory.GetCachedRuleOrders()') | If there are any cached rules, this method returns their order.<br/> |
| [GetQuadRuleSet(ExecutionMask, int)](StandardCellBoundaryQuadRuleFactory_GetQuadRuleSet_iYKQp9ZWwlbxzG9XJpmoNQ.md 'BoSSS.Foundation.Quadrature.StandardCellBoundaryQuadRuleFactory.GetQuadRuleSet(BoSSS.Foundation.Grid.ExecutionMask, int)') | Uses [Grid.RefElement.GetQuadratureRule](https://docs.microsoft.com/en-us/dotnet/api/Grid.RefElement.GetQuadratureRule 'Grid.RefElement.GetQuadratureRule') to create a quad rule<br/>(i.e., the quad rule is the same for all elements of<br/>[mask](StandardCellBoundaryQuadRuleFactory_GetQuadRuleSet_iYKQp9ZWwlbxzG9XJpmoNQ.md#BoSSS_Foundation_Quadrature_StandardCellBoundaryQuadRuleFactory_GetQuadRuleSet(BoSSS_Foundation_Grid_ExecutionMask_int)_mask 'BoSSS.Foundation.Quadrature.StandardCellBoundaryQuadRuleFactory.GetQuadRuleSet(BoSSS.Foundation.Grid.ExecutionMask, int).mask'))<br/> |
