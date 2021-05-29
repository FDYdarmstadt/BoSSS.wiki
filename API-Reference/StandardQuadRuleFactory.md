#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Quadrature](BoSSS_Foundation_Quadrature.md 'BoSSS.Foundation.Quadrature')
## StandardQuadRuleFactory Class
Standard quad rule factory that constructs quadrature rules that are  
suitable for continuous integrands.  
```csharp
public class StandardQuadRuleFactory :
BoSSS.Foundation.Quadrature.IQuadRuleFactory<BoSSS.Foundation.Quadrature.QuadRule>
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; StandardQuadRuleFactory  

Implements [BoSSS.Foundation.Quadrature.IQuadRuleFactory&lt;](IQuadRuleFactory_TQuadRule_.md 'BoSSS.Foundation.Quadrature.IQuadRuleFactory&lt;TQuadRule&gt;')[QuadRule](QuadRule.md 'BoSSS.Foundation.Quadrature.QuadRule')[&gt;](IQuadRuleFactory_TQuadRule_.md 'BoSSS.Foundation.Quadrature.IQuadRuleFactory&lt;TQuadRule&gt;')  

| Constructors | |
| :--- | :--- |
| [StandardQuadRuleFactory(RefElement)](StandardQuadRuleFactory__ctor_DJCukZ_G+QQhUH4fAwEzWw.md 'BoSSS.Foundation.Quadrature.StandardQuadRuleFactory.StandardQuadRuleFactory(BoSSS.Foundation.Grid.RefElements.RefElement)') | Constructs a new factory for the given simplex.<br/> |

| Properties | |
| :--- | :--- |
| [RefElement](StandardQuadRuleFactory_RefElement.md 'BoSSS.Foundation.Quadrature.StandardQuadRuleFactory.RefElement') | [RefElement](IQuadRuleFactory_TQuadRule__RefElement.md 'BoSSS.Foundation.Quadrature.IQuadRuleFactory&lt;TQuadRule&gt;.RefElement') |

| Methods | |
| :--- | :--- |
| [GetCachedRuleOrders()](StandardQuadRuleFactory_GetCachedRuleOrders().md 'BoSSS.Foundation.Quadrature.StandardQuadRuleFactory.GetCachedRuleOrders()') | If there are any cached rules, this method returns their order.<br/> |
| [GetQuadRuleSet(ExecutionMask, int)](StandardQuadRuleFactory_GetQuadRuleSet_oT8381soVkmunhxD6dpImQ.md 'BoSSS.Foundation.Quadrature.StandardQuadRuleFactory.GetQuadRuleSet(BoSSS.Foundation.Grid.ExecutionMask, int)') | Uses [Grid.RefElement.GetQuadratureRule](https://docs.microsoft.com/en-us/dotnet/api/Grid.RefElement.GetQuadratureRule 'Grid.RefElement.GetQuadratureRule') to create a quad rule<br/>(i.e., the quad rule is the same for all elements of<br/>[mask](StandardQuadRuleFactory_GetQuadRuleSet_oT8381soVkmunhxD6dpImQ.md#BoSSS_Foundation_Quadrature_StandardQuadRuleFactory_GetQuadRuleSet(BoSSS_Foundation_Grid_ExecutionMask_int)_mask 'BoSSS.Foundation.Quadrature.StandardQuadRuleFactory.GetQuadRuleSet(BoSSS.Foundation.Grid.ExecutionMask, int).mask'))<br/> |
