#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Quadrature](BoSSS_Foundation_Quadrature.md 'BoSSS.Foundation.Quadrature').[QuadratureScheme_Ext](QuadratureScheme_Ext.md 'BoSSS.Foundation.Quadrature.QuadratureScheme_Ext')
## QuadratureScheme_Ext.AddFactory&lt;R,TQuadRule,TDomain&gt;(R, IQuadRuleFactory&lt;TQuadRule&gt;, TDomain) Method
adds a factory to a quadrature scheme  
```csharp
public static R AddFactory<R,TQuadRule,TDomain>(this R scheme, BoSSS.Foundation.Quadrature.IQuadRuleFactory<TQuadRule> factory, TDomain domain=null)
    where R : BoSSS.Foundation.Quadrature.QuadratureScheme<TQuadRule, TDomain>
    where TQuadRule : BoSSS.Foundation.Quadrature.QuadRule
    where TDomain : BoSSS.Foundation.Grid.ExecutionMask;
```
#### Type parameters
<a name='BoSSS_Foundation_Quadrature_QuadratureScheme_Ext_AddFactory_R_TQuadRule_TDomain_(R_BoSSS_Foundation_Quadrature_IQuadRuleFactory_TQuadRule__TDomain)_R'></a>
`R`  
  
<a name='BoSSS_Foundation_Quadrature_QuadratureScheme_Ext_AddFactory_R_TQuadRule_TDomain_(R_BoSSS_Foundation_Quadrature_IQuadRuleFactory_TQuadRule__TDomain)_TQuadRule'></a>
`TQuadRule`  
  
<a name='BoSSS_Foundation_Quadrature_QuadratureScheme_Ext_AddFactory_R_TQuadRule_TDomain_(R_BoSSS_Foundation_Quadrature_IQuadRuleFactory_TQuadRule__TDomain)_TDomain'></a>
`TDomain`  
  
#### Parameters
<a name='BoSSS_Foundation_Quadrature_QuadratureScheme_Ext_AddFactory_R_TQuadRule_TDomain_(R_BoSSS_Foundation_Quadrature_IQuadRuleFactory_TQuadRule__TDomain)_scheme'></a>
`scheme` [R](QuadratureScheme_Ext_AddFactory_gKc1X4bpBV_kjgcrdnACSQ.md#BoSSS_Foundation_Quadrature_QuadratureScheme_Ext_AddFactory_R_TQuadRule_TDomain_(R_BoSSS_Foundation_Quadrature_IQuadRuleFactory_TQuadRule__TDomain)_R 'BoSSS.Foundation.Quadrature.QuadratureScheme_Ext.AddFactory&lt;R,TQuadRule,TDomain&gt;(R, BoSSS.Foundation.Quadrature.IQuadRuleFactory&lt;TQuadRule&gt;, TDomain).R')  
  
<a name='BoSSS_Foundation_Quadrature_QuadratureScheme_Ext_AddFactory_R_TQuadRule_TDomain_(R_BoSSS_Foundation_Quadrature_IQuadRuleFactory_TQuadRule__TDomain)_factory'></a>
`factory` [BoSSS.Foundation.Quadrature.IQuadRuleFactory&lt;](IQuadRuleFactory_TQuadRule_.md 'BoSSS.Foundation.Quadrature.IQuadRuleFactory&lt;TQuadRule&gt;')[TQuadRule](QuadratureScheme_Ext_AddFactory_gKc1X4bpBV_kjgcrdnACSQ.md#BoSSS_Foundation_Quadrature_QuadratureScheme_Ext_AddFactory_R_TQuadRule_TDomain_(R_BoSSS_Foundation_Quadrature_IQuadRuleFactory_TQuadRule__TDomain)_TQuadRule 'BoSSS.Foundation.Quadrature.QuadratureScheme_Ext.AddFactory&lt;R,TQuadRule,TDomain&gt;(R, BoSSS.Foundation.Quadrature.IQuadRuleFactory&lt;TQuadRule&gt;, TDomain).TQuadRule')[&gt;](IQuadRuleFactory_TQuadRule_.md 'BoSSS.Foundation.Quadrature.IQuadRuleFactory&lt;TQuadRule&gt;')  
  
<a name='BoSSS_Foundation_Quadrature_QuadratureScheme_Ext_AddFactory_R_TQuadRule_TDomain_(R_BoSSS_Foundation_Quadrature_IQuadRuleFactory_TQuadRule__TDomain)_domain'></a>
`domain` [TDomain](QuadratureScheme_Ext_AddFactory_gKc1X4bpBV_kjgcrdnACSQ.md#BoSSS_Foundation_Quadrature_QuadratureScheme_Ext_AddFactory_R_TQuadRule_TDomain_(R_BoSSS_Foundation_Quadrature_IQuadRuleFactory_TQuadRule__TDomain)_TDomain 'BoSSS.Foundation.Quadrature.QuadratureScheme_Ext.AddFactory&lt;R,TQuadRule,TDomain&gt;(R, BoSSS.Foundation.Quadrature.IQuadRuleFactory&lt;TQuadRule&gt;, TDomain).TDomain')  
  
#### Returns
[R](QuadratureScheme_Ext_AddFactory_gKc1X4bpBV_kjgcrdnACSQ.md#BoSSS_Foundation_Quadrature_QuadratureScheme_Ext_AddFactory_R_TQuadRule_TDomain_(R_BoSSS_Foundation_Quadrature_IQuadRuleFactory_TQuadRule__TDomain)_R 'BoSSS.Foundation.Quadrature.QuadratureScheme_Ext.AddFactory&lt;R,TQuadRule,TDomain&gt;(R, BoSSS.Foundation.Quadrature.IQuadRuleFactory&lt;TQuadRule&gt;, TDomain).R')  
