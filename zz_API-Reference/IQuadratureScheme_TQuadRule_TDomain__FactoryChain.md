#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Quadrature](BoSSS_Foundation_Quadrature.md 'BoSSS.Foundation.Quadrature').[IQuadratureScheme&lt;TQuadRule,TDomain&gt;](IQuadratureScheme_TQuadRule_TDomain_.md 'BoSSS.Foundation.Quadrature.IQuadratureScheme&lt;TQuadRule,TDomain&gt;')
## IQuadratureScheme&lt;TQuadRule,TDomain&gt;.FactoryChain Property
Quadrature rule factories which should be applied. The higher  
quadrature rules (those at higher indices) dominate, i.e. they  
overwrite the lower ones.  
```csharp
System.Collections.Generic.IEnumerable<BoSSS.Foundation.Quadrature.IFactoryDomainPair<TQuadRule,TDomain>> FactoryChain { get; }
```
#### Property Value
[System.Collections.Generic.IEnumerable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')[BoSSS.Foundation.Quadrature.IFactoryDomainPair&lt;](IFactoryDomainPair_TQuadRule_TDomain_.md 'BoSSS.Foundation.Quadrature.IFactoryDomainPair&lt;TQuadRule,TDomain&gt;')[TQuadRule](IQuadratureScheme_TQuadRule_TDomain_.md#BoSSS_Foundation_Quadrature_IQuadratureScheme_TQuadRule_TDomain__TQuadRule 'BoSSS.Foundation.Quadrature.IQuadratureScheme&lt;TQuadRule,TDomain&gt;.TQuadRule')[,](IFactoryDomainPair_TQuadRule_TDomain_.md 'BoSSS.Foundation.Quadrature.IFactoryDomainPair&lt;TQuadRule,TDomain&gt;')[TDomain](IQuadratureScheme_TQuadRule_TDomain_.md#BoSSS_Foundation_Quadrature_IQuadratureScheme_TQuadRule_TDomain__TDomain 'BoSSS.Foundation.Quadrature.IQuadratureScheme&lt;TQuadRule,TDomain&gt;.TDomain')[&gt;](IFactoryDomainPair_TQuadRule_TDomain_.md 'BoSSS.Foundation.Quadrature.IFactoryDomainPair&lt;TQuadRule,TDomain&gt;')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')
