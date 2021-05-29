#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Quadrature](BoSSS_Foundation_Quadrature.md 'BoSSS.Foundation.Quadrature').[QuadratureScheme&lt;TQuadRule,TDomain&gt;](QuadratureScheme_TQuadRule_TDomain_.md 'BoSSS.Foundation.Quadrature.QuadratureScheme&lt;TQuadRule,TDomain&gt;')
## QuadratureScheme&lt;TQuadRule,TDomain&gt;.FactoryDomainPair Class
Plain implementation of [IFactoryDomainPair&lt;TQuadRule,TDomain&gt;](IFactoryDomainPair_TQuadRule_TDomain_.md 'BoSSS.Foundation.Quadrature.IFactoryDomainPair&lt;TQuadRule,TDomain&gt;')
```csharp
private class QuadratureScheme<TQuadRule,TDomain>.FactoryDomainPair :
BoSSS.Foundation.Quadrature.IFactoryDomainPair<TQuadRule, TDomain>
    where TQuadRule : BoSSS.Foundation.Quadrature.QuadRule
    where TDomain : BoSSS.Foundation.Grid.ExecutionMask
```
#### Type parameters
<a name='BoSSS_Foundation_Quadrature_QuadratureScheme_TQuadRule_TDomain__FactoryDomainPair_TQuadRule'></a>
`TQuadRule`  
  
<a name='BoSSS_Foundation_Quadrature_QuadratureScheme_TQuadRule_TDomain__FactoryDomainPair_TDomain'></a>
`TDomain`  
  

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; FactoryDomainPair  

Implements [BoSSS.Foundation.Quadrature.IFactoryDomainPair&lt;](IFactoryDomainPair_TQuadRule_TDomain_.md 'BoSSS.Foundation.Quadrature.IFactoryDomainPair&lt;TQuadRule,TDomain&gt;')[TQuadRule](QuadratureScheme_TQuadRule_TDomain__FactoryDomainPair.md#BoSSS_Foundation_Quadrature_QuadratureScheme_TQuadRule_TDomain__FactoryDomainPair_TQuadRule 'BoSSS.Foundation.Quadrature.QuadratureScheme&lt;TQuadRule,TDomain&gt;.FactoryDomainPair.TQuadRule')[,](IFactoryDomainPair_TQuadRule_TDomain_.md 'BoSSS.Foundation.Quadrature.IFactoryDomainPair&lt;TQuadRule,TDomain&gt;')[TDomain](QuadratureScheme_TQuadRule_TDomain__FactoryDomainPair.md#BoSSS_Foundation_Quadrature_QuadratureScheme_TQuadRule_TDomain__FactoryDomainPair_TDomain 'BoSSS.Foundation.Quadrature.QuadratureScheme&lt;TQuadRule,TDomain&gt;.FactoryDomainPair.TDomain')[&gt;](IFactoryDomainPair_TQuadRule_TDomain_.md 'BoSSS.Foundation.Quadrature.IFactoryDomainPair&lt;TQuadRule,TDomain&gt;')  

| Constructors | |
| :--- | :--- |
| [FactoryDomainPair(IQuadRuleFactory&lt;TQuadRule&gt;, TDomain, Nullable&lt;int&gt;)](QuadratureScheme_TQuadRule_TDomain__FactoryDomainPair__ctor_JXCDfF7jRlTHX5DyMNotVg.md 'BoSSS.Foundation.Quadrature.QuadratureScheme&lt;TQuadRule,TDomain&gt;.FactoryDomainPair.FactoryDomainPair(BoSSS.Foundation.Quadrature.IQuadRuleFactory&lt;TQuadRule&gt;, TDomain, System.Nullable&lt;int&gt;)') | Just stores the given values.<br/> |

| Properties | |
| :--- | :--- |
| [Domain](QuadratureScheme_TQuadRule_TDomain__FactoryDomainPair_Domain.md 'BoSSS.Foundation.Quadrature.QuadratureScheme&lt;TQuadRule,TDomain&gt;.FactoryDomainPair.Domain') | [Domain](IFactoryDomainPair_TQuadRule_TDomain__Domain.md 'BoSSS.Foundation.Quadrature.IFactoryDomainPair&lt;TQuadRule,TDomain&gt;.Domain') |
| [Order](QuadratureScheme_TQuadRule_TDomain__FactoryDomainPair_Order.md 'BoSSS.Foundation.Quadrature.QuadratureScheme&lt;TQuadRule,TDomain&gt;.FactoryDomainPair.Order') | An optional order that overrides the order passed to<br/>[RuleFactory](QuadratureScheme_TQuadRule_TDomain__FactoryDomainPair_RuleFactory.md 'BoSSS.Foundation.Quadrature.QuadratureScheme&lt;TQuadRule,TDomain&gt;.FactoryDomainPair.RuleFactory').<br/> |
| [RuleFactory](QuadratureScheme_TQuadRule_TDomain__FactoryDomainPair_RuleFactory.md 'BoSSS.Foundation.Quadrature.QuadratureScheme&lt;TQuadRule,TDomain&gt;.FactoryDomainPair.RuleFactory') | [RuleFactory](IFactoryDomainPair_TQuadRule_TDomain__RuleFactory.md 'BoSSS.Foundation.Quadrature.IFactoryDomainPair&lt;TQuadRule,TDomain&gt;.RuleFactory') |
