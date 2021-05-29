#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Quadrature](BoSSS_Foundation_Quadrature.md 'BoSSS.Foundation.Quadrature')
## FixedRuleFactory&lt;T&gt; Class
Helper class that wraps a given quadrature rule into a  
[IQuadRuleFactory&lt;TQuadRule&gt;](IQuadRuleFactory_TQuadRule_.md 'BoSSS.Foundation.Quadrature.IQuadRuleFactory&lt;TQuadRule&gt;'). Mainly exists to support  
legacy code. New code should directly provide a quad rule factory.  
```csharp
public class FixedRuleFactory<T> :
BoSSS.Foundation.Quadrature.IQuadRuleFactory<T>
    where T : BoSSS.Foundation.Quadrature.QuadRule
```
#### Type parameters
<a name='BoSSS_Foundation_Quadrature_FixedRuleFactory_T__T'></a>
`T`  
  

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; FixedRuleFactory&lt;T&gt;  

Implements [BoSSS.Foundation.Quadrature.IQuadRuleFactory&lt;](IQuadRuleFactory_TQuadRule_.md 'BoSSS.Foundation.Quadrature.IQuadRuleFactory&lt;TQuadRule&gt;')[T](FixedRuleFactory_T_.md#BoSSS_Foundation_Quadrature_FixedRuleFactory_T__T 'BoSSS.Foundation.Quadrature.FixedRuleFactory&lt;T&gt;.T')[&gt;](IQuadRuleFactory_TQuadRule_.md 'BoSSS.Foundation.Quadrature.IQuadRuleFactory&lt;TQuadRule&gt;')  

| Constructors | |
| :--- | :--- |
| [FixedRuleFactory(T)](FixedRuleFactory_T___ctor_SwNgSC9ovBGoWapPu3m5sQ.md 'BoSSS.Foundation.Quadrature.FixedRuleFactory&lt;T&gt;.FixedRuleFactory(T)') | Constructs the factory.<br/> |

| Properties | |
| :--- | :--- |
| [RefElement](FixedRuleFactory_T__RefElement.md 'BoSSS.Foundation.Quadrature.FixedRuleFactory&lt;T&gt;.RefElement') | Not implemented since it isn't required.<br/> |

| Methods | |
| :--- | :--- |
| [GetCachedRuleOrders()](FixedRuleFactory_T__GetCachedRuleOrders().md 'BoSSS.Foundation.Quadrature.FixedRuleFactory&lt;T&gt;.GetCachedRuleOrders()') | If there are any cached rules, this method returns their order.<br/> |
| [GetQuadRuleSet(ExecutionMask, int)](FixedRuleFactory_T__GetQuadRuleSet_hoHatMmVmy34dQxxY0po4w.md 'BoSSS.Foundation.Quadrature.FixedRuleFactory&lt;T&gt;.GetQuadRuleSet(BoSSS.Foundation.Grid.ExecutionMask, int)') | Returns the quad rule supplied to the constructor for every<br/>single chunk in [mask](FixedRuleFactory_T__GetQuadRuleSet_hoHatMmVmy34dQxxY0po4w.md#BoSSS_Foundation_Quadrature_FixedRuleFactory_T__GetQuadRuleSet(BoSSS_Foundation_Grid_ExecutionMask_int)_mask 'BoSSS.Foundation.Quadrature.FixedRuleFactory&lt;T&gt;.GetQuadRuleSet(BoSSS.Foundation.Grid.ExecutionMask, int).mask').<br/> |
