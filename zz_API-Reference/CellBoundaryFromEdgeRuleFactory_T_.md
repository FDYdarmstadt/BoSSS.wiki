#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Quadrature](BoSSS_Foundation_Quadrature.md 'BoSSS.Foundation.Quadrature')
## CellBoundaryFromEdgeRuleFactory&lt;T&gt; Class
Wrapper that creates quadrature rules in the volume coordinate  
system from rules given by a [IQuadRuleFactory&lt;TQuadRule&gt;](IQuadRuleFactory_TQuadRule_.md 'BoSSS.Foundation.Quadrature.IQuadRuleFactory&lt;TQuadRule&gt;')s that  
create rules on the edges of a [RefElement](CellBoundaryFromEdgeRuleFactory_T__RefElement.md 'BoSSS.Foundation.Quadrature.CellBoundaryFromEdgeRuleFactory&lt;T&gt;.RefElement').  
```csharp
public class CellBoundaryFromEdgeRuleFactory<T> :
BoSSS.Foundation.Quadrature.IQuadRuleFactory<T>
    where T : BoSSS.Foundation.Quadrature.CellBoundaryQuadRule, new()
```
#### Type parameters
<a name='BoSSS_Foundation_Quadrature_CellBoundaryFromEdgeRuleFactory_T__T'></a>
`T`  
  

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; CellBoundaryFromEdgeRuleFactory&lt;T&gt;  

Implements [BoSSS.Foundation.Quadrature.IQuadRuleFactory&lt;](IQuadRuleFactory_TQuadRule_.md 'BoSSS.Foundation.Quadrature.IQuadRuleFactory&lt;TQuadRule&gt;')[T](CellBoundaryFromEdgeRuleFactory_T_.md#BoSSS_Foundation_Quadrature_CellBoundaryFromEdgeRuleFactory_T__T 'BoSSS.Foundation.Quadrature.CellBoundaryFromEdgeRuleFactory&lt;T&gt;.T')[&gt;](IQuadRuleFactory_TQuadRule_.md 'BoSSS.Foundation.Quadrature.IQuadRuleFactory&lt;TQuadRule&gt;')  

| Constructors | |
| :--- | :--- |
| [CellBoundaryFromEdgeRuleFactory(IGridData, RefElement, IQuadRuleFactory&lt;QuadRule&gt;)](CellBoundaryFromEdgeRuleFactory_T___ctor_SpRHSywQcgB1XhSJaWkBqA.md 'BoSSS.Foundation.Quadrature.CellBoundaryFromEdgeRuleFactory&lt;T&gt;.CellBoundaryFromEdgeRuleFactory(BoSSS.Foundation.Grid.IGridData, BoSSS.Foundation.Grid.RefElements.RefElement, BoSSS.Foundation.Quadrature.IQuadRuleFactory&lt;BoSSS.Foundation.Quadrature.QuadRule&gt;)') | Constructs a wrapper for [edgeRuleFactory](CellBoundaryFromEdgeRuleFactory_T___ctor_SpRHSywQcgB1XhSJaWkBqA.md#BoSSS_Foundation_Quadrature_CellBoundaryFromEdgeRuleFactory_T__CellBoundaryFromEdgeRuleFactory(BoSSS_Foundation_Grid_IGridData_BoSSS_Foundation_Grid_RefElements_RefElement_BoSSS_Foundation_Quadrature_IQuadRuleFactory_BoSSS_Foundation_Quadrature_QuadRule_)_edgeRuleFactory 'BoSSS.Foundation.Quadrature.CellBoundaryFromEdgeRuleFactory&lt;T&gt;.CellBoundaryFromEdgeRuleFactory(BoSSS.Foundation.Grid.IGridData, BoSSS.Foundation.Grid.RefElements.RefElement, BoSSS.Foundation.Quadrature.IQuadRuleFactory&lt;BoSSS.Foundation.Quadrature.QuadRule&gt;).edgeRuleFactory').<br/> |

| Fields | |
| :--- | :--- |
| [context](CellBoundaryFromEdgeRuleFactory_T__context.md 'BoSSS.Foundation.Quadrature.CellBoundaryFromEdgeRuleFactory&lt;T&gt;.context') | Omnipresent context<br/> |
| [edgeRuleFactory](CellBoundaryFromEdgeRuleFactory_T__edgeRuleFactory.md 'BoSSS.Foundation.Quadrature.CellBoundaryFromEdgeRuleFactory&lt;T&gt;.edgeRuleFactory') | The factory to be wrapped<br/> |

| Properties | |
| :--- | :--- |
| [RefElement](CellBoundaryFromEdgeRuleFactory_T__RefElement.md 'BoSSS.Foundation.Quadrature.CellBoundaryFromEdgeRuleFactory&lt;T&gt;.RefElement') | [RefElement](IQuadRuleFactory_TQuadRule__RefElement.md 'BoSSS.Foundation.Quadrature.IQuadRuleFactory&lt;TQuadRule&gt;.RefElement') |

| Methods | |
| :--- | :--- |
| [GetCachedRuleOrders()](CellBoundaryFromEdgeRuleFactory_T__GetCachedRuleOrders().md 'BoSSS.Foundation.Quadrature.CellBoundaryFromEdgeRuleFactory&lt;T&gt;.GetCachedRuleOrders()') | If there are any cached rules, this method returns their order.<br/> |
| [GetQuadRuleSet(ExecutionMask, int)](CellBoundaryFromEdgeRuleFactory_T__GetQuadRuleSet_ltLKLmPuufqNjajhFKZV6Q.md 'BoSSS.Foundation.Quadrature.CellBoundaryFromEdgeRuleFactory&lt;T&gt;.GetQuadRuleSet(BoSSS.Foundation.Grid.ExecutionMask, int)') | Uses the given edge rule factory to create quadrature rules for<br/>the boundaries of all cells in [mask](CellBoundaryFromEdgeRuleFactory_T__GetQuadRuleSet_ltLKLmPuufqNjajhFKZV6Q.md#BoSSS_Foundation_Quadrature_CellBoundaryFromEdgeRuleFactory_T__GetQuadRuleSet(BoSSS_Foundation_Grid_ExecutionMask_int)_mask 'BoSSS.Foundation.Quadrature.CellBoundaryFromEdgeRuleFactory&lt;T&gt;.GetQuadRuleSet(BoSSS.Foundation.Grid.ExecutionMask, int).mask').<br/> |
