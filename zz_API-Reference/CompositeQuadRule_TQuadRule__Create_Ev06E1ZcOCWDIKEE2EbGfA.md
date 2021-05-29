#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Quadrature](BoSSS_Foundation_Quadrature.md 'BoSSS.Foundation.Quadrature').[CompositeQuadRule&lt;TQuadRule&gt;](CompositeQuadRule_TQuadRule_.md 'BoSSS.Foundation.Quadrature.CompositeQuadRule&lt;TQuadRule&gt;')
## CompositeQuadRule&lt;TQuadRule&gt;.Create&lt;TDomain&gt;(IQuadRuleFactory&lt;TQuadRule&gt;, int, TDomain) Method
Creates a new composite quadrature rules of minimal order  
[order](CompositeQuadRule_TQuadRule__Create_Ev06E1ZcOCWDIKEE2EbGfA.md#BoSSS_Foundation_Quadrature_CompositeQuadRule_TQuadRule__Create_TDomain_(BoSSS_Foundation_Quadrature_IQuadRuleFactory_TQuadRule__int_TDomain)_order 'BoSSS.Foundation.Quadrature.CompositeQuadRule&lt;TQuadRule&gt;.Create&lt;TDomain&gt;(BoSSS.Foundation.Quadrature.IQuadRuleFactory&lt;TQuadRule&gt;, int, TDomain).order') from a single quadrature rule factory and  
an associated domain of integration.   
```csharp
public static BoSSS.Foundation.Quadrature.CompositeQuadRule<TQuadRule> Create<TDomain>(BoSSS.Foundation.Quadrature.IQuadRuleFactory<TQuadRule> ruleFactory, int order, TDomain domain)
    where TDomain : BoSSS.Foundation.Grid.ExecutionMask;
```
#### Type parameters
<a name='BoSSS_Foundation_Quadrature_CompositeQuadRule_TQuadRule__Create_TDomain_(BoSSS_Foundation_Quadrature_IQuadRuleFactory_TQuadRule__int_TDomain)_TDomain'></a>
`TDomain`  
The type of the domain to be integrated over.  
  
#### Parameters
<a name='BoSSS_Foundation_Quadrature_CompositeQuadRule_TQuadRule__Create_TDomain_(BoSSS_Foundation_Quadrature_IQuadRuleFactory_TQuadRule__int_TDomain)_ruleFactory'></a>
`ruleFactory` [BoSSS.Foundation.Quadrature.IQuadRuleFactory&lt;](IQuadRuleFactory_TQuadRule_.md 'BoSSS.Foundation.Quadrature.IQuadRuleFactory&lt;TQuadRule&gt;')[TQuadRule](CompositeQuadRule_TQuadRule_.md#BoSSS_Foundation_Quadrature_CompositeQuadRule_TQuadRule__TQuadRule 'BoSSS.Foundation.Quadrature.CompositeQuadRule&lt;TQuadRule&gt;.TQuadRule')[&gt;](IQuadRuleFactory_TQuadRule_.md 'BoSSS.Foundation.Quadrature.IQuadRuleFactory&lt;TQuadRule&gt;')  
The quadrature rule factory to be used to create the quadrature  
rules for the given domain.  
  
<a name='BoSSS_Foundation_Quadrature_CompositeQuadRule_TQuadRule__Create_TDomain_(BoSSS_Foundation_Quadrature_IQuadRuleFactory_TQuadRule__int_TDomain)_order'></a>
`order` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
The minimal order of the quadrature rules to be used. See  
[GetQuadRuleSet(ExecutionMask, int)](IQuadRuleFactory_TQuadRule__GetQuadRuleSet_0Xkp4QWCevhP6NhryBc_bA.md 'BoSSS.Foundation.Quadrature.IQuadRuleFactory&lt;TQuadRule&gt;.GetQuadRuleSet(BoSSS.Foundation.Grid.ExecutionMask, int)').  
  
<a name='BoSSS_Foundation_Quadrature_CompositeQuadRule_TQuadRule__Create_TDomain_(BoSSS_Foundation_Quadrature_IQuadRuleFactory_TQuadRule__int_TDomain)_domain'></a>
`domain` [TDomain](CompositeQuadRule_TQuadRule__Create_Ev06E1ZcOCWDIKEE2EbGfA.md#BoSSS_Foundation_Quadrature_CompositeQuadRule_TQuadRule__Create_TDomain_(BoSSS_Foundation_Quadrature_IQuadRuleFactory_TQuadRule__int_TDomain)_TDomain 'BoSSS.Foundation.Quadrature.CompositeQuadRule&lt;TQuadRule&gt;.Create&lt;TDomain&gt;(BoSSS.Foundation.Quadrature.IQuadRuleFactory&lt;TQuadRule&gt;, int, TDomain).TDomain')  
The domain to be integrated over.  
  
#### Returns
[BoSSS.Foundation.Quadrature.CompositeQuadRule&lt;](CompositeQuadRule_TQuadRule_.md 'BoSSS.Foundation.Quadrature.CompositeQuadRule&lt;TQuadRule&gt;')[TQuadRule](CompositeQuadRule_TQuadRule_.md#BoSSS_Foundation_Quadrature_CompositeQuadRule_TQuadRule__TQuadRule 'BoSSS.Foundation.Quadrature.CompositeQuadRule&lt;TQuadRule&gt;.TQuadRule')[&gt;](CompositeQuadRule_TQuadRule_.md 'BoSSS.Foundation.Quadrature.CompositeQuadRule&lt;TQuadRule&gt;')  
A composite rule containing the quadrature rules associated with  
all elements of the given domain.  
### Remarks
The main specialty about the resulting composite rule is that the  
implementation guarantees that the sets of nodes and weights  
associated to the respective quadrature rules share the <b>same</b>  
objects of their contents are equal. This is allows for the  
optimization of the execution of the quadrature itself.  
