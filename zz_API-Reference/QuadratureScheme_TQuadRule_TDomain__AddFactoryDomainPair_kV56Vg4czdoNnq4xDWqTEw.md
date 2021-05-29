#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Quadrature](BoSSS_Foundation_Quadrature.md 'BoSSS.Foundation.Quadrature').[QuadratureScheme&lt;TQuadRule,TDomain&gt;](QuadratureScheme_TQuadRule_TDomain_.md 'BoSSS.Foundation.Quadrature.QuadratureScheme&lt;TQuadRule,TDomain&gt;')
## QuadratureScheme&lt;TQuadRule,TDomain&gt;.AddFactoryDomainPair(IQuadRuleFactory&lt;TQuadRule&gt;, TDomain, Nullable&lt;int&gt;) Method
Allows to add factories to [FactoryChain](QuadratureScheme_TQuadRule_TDomain__FactoryChain.md 'BoSSS.Foundation.Quadrature.QuadratureScheme&lt;TQuadRule,TDomain&gt;.FactoryChain'). Factories  
added <b>later</b> will <b>dominate</b> over the ones that have  
been added earlier. That is, in case of conflicts (more than one  
factory assigned to the same (sub-)domain), the one added later  
will be chosen.  
```csharp
public BoSSS.Foundation.Quadrature.QuadratureScheme<TQuadRule,TDomain> AddFactoryDomainPair(BoSSS.Foundation.Quadrature.IQuadRuleFactory<TQuadRule> factory, TDomain domain=null, System.Nullable<int> order=null);
```
#### Parameters
<a name='BoSSS_Foundation_Quadrature_QuadratureScheme_TQuadRule_TDomain__AddFactoryDomainPair(BoSSS_Foundation_Quadrature_IQuadRuleFactory_TQuadRule__TDomain_System_Nullable_int_)_factory'></a>
`factory` [BoSSS.Foundation.Quadrature.IQuadRuleFactory&lt;](IQuadRuleFactory_TQuadRule_.md 'BoSSS.Foundation.Quadrature.IQuadRuleFactory&lt;TQuadRule&gt;')[TQuadRule](QuadratureScheme_TQuadRule_TDomain_.md#BoSSS_Foundation_Quadrature_QuadratureScheme_TQuadRule_TDomain__TQuadRule 'BoSSS.Foundation.Quadrature.QuadratureScheme&lt;TQuadRule,TDomain&gt;.TQuadRule')[&gt;](IQuadRuleFactory_TQuadRule_.md 'BoSSS.Foundation.Quadrature.IQuadRuleFactory&lt;TQuadRule&gt;')  
The factory to be added.  
  
<a name='BoSSS_Foundation_Quadrature_QuadratureScheme_TQuadRule_TDomain__AddFactoryDomainPair(BoSSS_Foundation_Quadrature_IQuadRuleFactory_TQuadRule__TDomain_System_Nullable_int_)_domain'></a>
`domain` [TDomain](QuadratureScheme_TQuadRule_TDomain_.md#BoSSS_Foundation_Quadrature_QuadratureScheme_TQuadRule_TDomain__TDomain 'BoSSS.Foundation.Quadrature.QuadratureScheme&lt;TQuadRule,TDomain&gt;.TDomain')  
The domain on which [factory](QuadratureScheme_TQuadRule_TDomain__AddFactoryDomainPair_kV56Vg4czdoNnq4xDWqTEw.md#BoSSS_Foundation_Quadrature_QuadratureScheme_TQuadRule_TDomain__AddFactoryDomainPair(BoSSS_Foundation_Quadrature_IQuadRuleFactory_TQuadRule__TDomain_System_Nullable_int_)_factory 'BoSSS.Foundation.Quadrature.QuadratureScheme&lt;TQuadRule,TDomain&gt;.AddFactoryDomainPair(BoSSS.Foundation.Quadrature.IQuadRuleFactory&lt;TQuadRule&gt;, TDomain, System.Nullable&lt;int&gt;).factory') should act.  
  
<a name='BoSSS_Foundation_Quadrature_QuadratureScheme_TQuadRule_TDomain__AddFactoryDomainPair(BoSSS_Foundation_Quadrature_IQuadRuleFactory_TQuadRule__TDomain_System_Nullable_int_)_order'></a>
`order` [System.Nullable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')  
An optional order that overrides the order passed to  
[Compile(IGridData, int)](QuadratureScheme_TQuadRule_TDomain__Compile_ldleghGEu3N2OImHVXIFYg.md 'BoSSS.Foundation.Quadrature.QuadratureScheme&lt;TQuadRule,TDomain&gt;.Compile(BoSSS.Foundation.Grid.IGridData, int)').  
  
#### Returns
[BoSSS.Foundation.Quadrature.QuadratureScheme&lt;](QuadratureScheme_TQuadRule_TDomain_.md 'BoSSS.Foundation.Quadrature.QuadratureScheme&lt;TQuadRule,TDomain&gt;')[TQuadRule](QuadratureScheme_TQuadRule_TDomain_.md#BoSSS_Foundation_Quadrature_QuadratureScheme_TQuadRule_TDomain__TQuadRule 'BoSSS.Foundation.Quadrature.QuadratureScheme&lt;TQuadRule,TDomain&gt;.TQuadRule')[,](QuadratureScheme_TQuadRule_TDomain_.md 'BoSSS.Foundation.Quadrature.QuadratureScheme&lt;TQuadRule,TDomain&gt;')[TDomain](QuadratureScheme_TQuadRule_TDomain_.md#BoSSS_Foundation_Quadrature_QuadratureScheme_TQuadRule_TDomain__TDomain 'BoSSS.Foundation.Quadrature.QuadratureScheme&lt;TQuadRule,TDomain&gt;.TDomain')[&gt;](QuadratureScheme_TQuadRule_TDomain_.md 'BoSSS.Foundation.Quadrature.QuadratureScheme&lt;TQuadRule,TDomain&gt;')  
This object (to allow for fluent addition of multiple factories).  
