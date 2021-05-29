#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Quadrature](BoSSS_Foundation_Quadrature.md 'BoSSS.Foundation.Quadrature')
## IQuadRuleFactory&lt;TQuadRule&gt; Interface
Common interface for all providers of quadrature rules.  
```csharp
public interface IQuadRuleFactory<out TQuadRule>
    where TQuadRule : BoSSS.Foundation.Quadrature.QuadRule
```
#### Type parameters
<a name='BoSSS_Foundation_Quadrature_IQuadRuleFactory_TQuadRule__TQuadRule'></a>
`TQuadRule`  
The type of the quadrature rules to be created by the factory.  
  

Derived  
&#8627; [CellBoundaryFromEdgeRuleFactory&lt;T&gt;](CellBoundaryFromEdgeRuleFactory_T_.md 'BoSSS.Foundation.Quadrature.CellBoundaryFromEdgeRuleFactory&lt;T&gt;')  
&#8627; [EdgeRuleFromCellBoundaryFactory](EdgeRuleFromCellBoundaryFactory.md 'BoSSS.Foundation.Quadrature.EdgeRuleFromCellBoundaryFactory')  
&#8627; [FixedRuleFactory&lt;T&gt;](FixedRuleFactory_T_.md 'BoSSS.Foundation.Quadrature.FixedRuleFactory&lt;T&gt;')  
&#8627; [StandardCellBoundaryQuadRuleFactory](StandardCellBoundaryQuadRuleFactory.md 'BoSSS.Foundation.Quadrature.StandardCellBoundaryQuadRuleFactory')  
&#8627; [StandardDoubleEdgeRuleFactory](StandardDoubleEdgeRuleFactory.md 'BoSSS.Foundation.Quadrature.StandardDoubleEdgeRuleFactory')  
&#8627; [StandardQuadRuleFactory](StandardQuadRuleFactory.md 'BoSSS.Foundation.Quadrature.StandardQuadRuleFactory')  
### Remarks
The interface has been designed such that it is covariant in its type  
parameter (hence the "out" keyword). As a result, assignments of the  
type  
```csharp
  
IQuadRuleFactory<CellBndQuadRulegt; factory = someFactory;  
IQuadRuleFactory<QuadRulegt variableUsingBasetype = factory;  
```
  
are perfectly valid. To achieve this, the signature of  
[GetQuadRuleSet(ExecutionMask, int)](IQuadRuleFactory_TQuadRule__GetQuadRuleSet_0Xkp4QWCevhP6NhryBc_bA.md 'BoSSS.Foundation.Quadrature.IQuadRuleFactory&lt;TQuadRule&gt;.GetQuadRuleSet(BoSSS.Foundation.Grid.ExecutionMask, int)') had to been changed to a type that is  
also covariant in its type parameter (which is not true, for instance,  
in case of [System.Collections.Generic.IDictionary&lt;&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IDictionary-2 'System.Collections.Generic.IDictionary`2').  

| Properties | |
| :--- | :--- |
| [RefElement](IQuadRuleFactory_TQuadRule__RefElement.md 'BoSSS.Foundation.Quadrature.IQuadRuleFactory&lt;TQuadRule&gt;.RefElement') | The reference element to be integrated over.<br/> |

| Methods | |
| :--- | :--- |
| [GetCachedRuleOrders()](IQuadRuleFactory_TQuadRule__GetCachedRuleOrders().md 'BoSSS.Foundation.Quadrature.IQuadRuleFactory&lt;TQuadRule&gt;.GetCachedRuleOrders()') | If there are any cached rules, this method returns their order.<br/> |
| [GetQuadRuleSet(ExecutionMask, int)](IQuadRuleFactory_TQuadRule__GetQuadRuleSet_0Xkp4QWCevhP6NhryBc_bA.md 'BoSSS.Foundation.Quadrature.IQuadRuleFactory&lt;TQuadRule&gt;.GetQuadRuleSet(BoSSS.Foundation.Grid.ExecutionMask, int)') | Creates the quadrature rules for all elements (i.e., cell or edges)<br/>in [mask](IQuadRuleFactory_TQuadRule__GetQuadRuleSet_0Xkp4QWCevhP6NhryBc_bA.md#BoSSS_Foundation_Quadrature_IQuadRuleFactory_TQuadRule__GetQuadRuleSet(BoSSS_Foundation_Grid_ExecutionMask_int)_mask 'BoSSS.Foundation.Quadrature.IQuadRuleFactory&lt;TQuadRule&gt;.GetQuadRuleSet(BoSSS.Foundation.Grid.ExecutionMask, int).mask'). The used quadrature rules have an order<br/>of [order](IQuadRuleFactory_TQuadRule__GetQuadRuleSet_0Xkp4QWCevhP6NhryBc_bA.md#BoSSS_Foundation_Quadrature_IQuadRuleFactory_TQuadRule__GetQuadRuleSet(BoSSS_Foundation_Grid_ExecutionMask_int)_order 'BoSSS.Foundation.Quadrature.IQuadRuleFactory&lt;TQuadRule&gt;.GetQuadRuleSet(BoSSS.Foundation.Grid.ExecutionMask, int).order'). The chunks used as keys of the<br/>resulting dictionary are subsets of the chunks of<br/>[mask](IQuadRuleFactory_TQuadRule__GetQuadRuleSet_0Xkp4QWCevhP6NhryBc_bA.md#BoSSS_Foundation_Quadrature_IQuadRuleFactory_TQuadRule__GetQuadRuleSet(BoSSS_Foundation_Grid_ExecutionMask_int)_mask 'BoSSS.Foundation.Quadrature.IQuadRuleFactory&lt;TQuadRule&gt;.GetQuadRuleSet(BoSSS.Foundation.Grid.ExecutionMask, int).mask'). Depending on the implementation, the<br/>quadrature rule may or may not vary from cell to cell which implies<br/>that the chunks may or may not be equal to the chunks of<br/>[mask](IQuadRuleFactory_TQuadRule__GetQuadRuleSet_0Xkp4QWCevhP6NhryBc_bA.md#BoSSS_Foundation_Quadrature_IQuadRuleFactory_TQuadRule__GetQuadRuleSet(BoSSS_Foundation_Grid_ExecutionMask_int)_mask 'BoSSS.Foundation.Quadrature.IQuadRuleFactory&lt;TQuadRule&gt;.GetQuadRuleSet(BoSSS.Foundation.Grid.ExecutionMask, int).mask').<br/> |
