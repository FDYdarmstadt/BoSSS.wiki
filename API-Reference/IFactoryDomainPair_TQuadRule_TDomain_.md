#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Quadrature](BoSSS_Foundation_Quadrature.md 'BoSSS.Foundation.Quadrature')
## IFactoryDomainPair&lt;TQuadRule,TDomain&gt; Interface
A pairing of a quadrature rule factory and its assigned domain.  
```csharp
public interface IFactoryDomainPair<out TQuadRule,out TDomain>
    where TQuadRule : BoSSS.Foundation.Quadrature.QuadRule
    where TDomain : BoSSS.Foundation.Grid.ExecutionMask
```
#### Type parameters
<a name='BoSSS_Foundation_Quadrature_IFactoryDomainPair_TQuadRule_TDomain__TQuadRule'></a>
`TQuadRule`  
The type of the quadrature rules created by the factory.  
  
<a name='BoSSS_Foundation_Quadrature_IFactoryDomainPair_TQuadRule_TDomain__TDomain'></a>
`TDomain`  
The type of the domain to be considered (e.g. cells or edges).  
  

Derived  
&#8627; [FactoryDomainPair](QuadratureScheme_TQuadRule_TDomain__FactoryDomainPair.md 'BoSSS.Foundation.Quadrature.QuadratureScheme&lt;TQuadRule,TDomain&gt;.FactoryDomainPair')  

| Properties | |
| :--- | :--- |
| [Domain](IFactoryDomainPair_TQuadRule_TDomain__Domain.md 'BoSSS.Foundation.Quadrature.IFactoryDomainPair&lt;TQuadRule,TDomain&gt;.Domain') | The domain of integration<br/> |
| [Order](IFactoryDomainPair_TQuadRule_TDomain__Order.md 'BoSSS.Foundation.Quadrature.IFactoryDomainPair&lt;TQuadRule,TDomain&gt;.Order') | An optional order that overrides the order passed to<br/>[RuleFactory](IFactoryDomainPair_TQuadRule_TDomain__RuleFactory.md 'BoSSS.Foundation.Quadrature.IFactoryDomainPair&lt;TQuadRule,TDomain&gt;.RuleFactory').<br/> |
| [RuleFactory](IFactoryDomainPair_TQuadRule_TDomain__RuleFactory.md 'BoSSS.Foundation.Quadrature.IFactoryDomainPair&lt;TQuadRule,TDomain&gt;.RuleFactory') | A factory for quadrature rules<br/> |
