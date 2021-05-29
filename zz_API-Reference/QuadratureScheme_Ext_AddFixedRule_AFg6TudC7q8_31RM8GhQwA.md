#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Quadrature](BoSSS_Foundation_Quadrature.md 'BoSSS.Foundation.Quadrature').[QuadratureScheme_Ext](QuadratureScheme_Ext.md 'BoSSS.Foundation.Quadrature.QuadratureScheme_Ext')
## QuadratureScheme_Ext.AddFixedRule&lt;R,TQuadRule,TDomain&gt;(R, TQuadRule, TDomain) Method
adds a fixed rule to the quadrature scheme [scheme](QuadratureScheme_Ext_AddFixedRule_AFg6TudC7q8_31RM8GhQwA.md#BoSSS_Foundation_Quadrature_QuadratureScheme_Ext_AddFixedRule_R_TQuadRule_TDomain_(R_TQuadRule_TDomain)_scheme 'BoSSS.Foundation.Quadrature.QuadratureScheme_Ext.AddFixedRule&lt;R,TQuadRule,TDomain&gt;(R, TQuadRule, TDomain).scheme');  
this can be used to explicitly specify a quadrature rule, the choice of the order during the compilation of the scheme  
(see [Compile(IGridData, int)](QuadratureScheme_TQuadRule_TDomain__Compile_ldleghGEu3N2OImHVXIFYg.md 'BoSSS.Foundation.Quadrature.QuadratureScheme&lt;TQuadRule,TDomain&gt;.Compile(BoSSS.Foundation.Grid.IGridData, int)')) will have no effect.  
```csharp
public static R AddFixedRule<R,TQuadRule,TDomain>(this R scheme, TQuadRule fixedRule, TDomain domain=null)
    where R : BoSSS.Foundation.Quadrature.QuadratureScheme<TQuadRule, TDomain>
    where TQuadRule : BoSSS.Foundation.Quadrature.QuadRule
    where TDomain : BoSSS.Foundation.Grid.ExecutionMask;
```
#### Type parameters
<a name='BoSSS_Foundation_Quadrature_QuadratureScheme_Ext_AddFixedRule_R_TQuadRule_TDomain_(R_TQuadRule_TDomain)_R'></a>
`R`  
  
<a name='BoSSS_Foundation_Quadrature_QuadratureScheme_Ext_AddFixedRule_R_TQuadRule_TDomain_(R_TQuadRule_TDomain)_TQuadRule'></a>
`TQuadRule`  
  
<a name='BoSSS_Foundation_Quadrature_QuadratureScheme_Ext_AddFixedRule_R_TQuadRule_TDomain_(R_TQuadRule_TDomain)_TDomain'></a>
`TDomain`  
  
#### Parameters
<a name='BoSSS_Foundation_Quadrature_QuadratureScheme_Ext_AddFixedRule_R_TQuadRule_TDomain_(R_TQuadRule_TDomain)_scheme'></a>
`scheme` [R](QuadratureScheme_Ext_AddFixedRule_AFg6TudC7q8_31RM8GhQwA.md#BoSSS_Foundation_Quadrature_QuadratureScheme_Ext_AddFixedRule_R_TQuadRule_TDomain_(R_TQuadRule_TDomain)_R 'BoSSS.Foundation.Quadrature.QuadratureScheme_Ext.AddFixedRule&lt;R,TQuadRule,TDomain&gt;(R, TQuadRule, TDomain).R')  
  
<a name='BoSSS_Foundation_Quadrature_QuadratureScheme_Ext_AddFixedRule_R_TQuadRule_TDomain_(R_TQuadRule_TDomain)_fixedRule'></a>
`fixedRule` [TQuadRule](QuadratureScheme_Ext_AddFixedRule_AFg6TudC7q8_31RM8GhQwA.md#BoSSS_Foundation_Quadrature_QuadratureScheme_Ext_AddFixedRule_R_TQuadRule_TDomain_(R_TQuadRule_TDomain)_TQuadRule 'BoSSS.Foundation.Quadrature.QuadratureScheme_Ext.AddFixedRule&lt;R,TQuadRule,TDomain&gt;(R, TQuadRule, TDomain).TQuadRule')  
  
<a name='BoSSS_Foundation_Quadrature_QuadratureScheme_Ext_AddFixedRule_R_TQuadRule_TDomain_(R_TQuadRule_TDomain)_domain'></a>
`domain` [TDomain](QuadratureScheme_Ext_AddFixedRule_AFg6TudC7q8_31RM8GhQwA.md#BoSSS_Foundation_Quadrature_QuadratureScheme_Ext_AddFixedRule_R_TQuadRule_TDomain_(R_TQuadRule_TDomain)_TDomain 'BoSSS.Foundation.Quadrature.QuadratureScheme_Ext.AddFixedRule&lt;R,TQuadRule,TDomain&gt;(R, TQuadRule, TDomain).TDomain')  
  
#### Returns
[R](QuadratureScheme_Ext_AddFixedRule_AFg6TudC7q8_31RM8GhQwA.md#BoSSS_Foundation_Quadrature_QuadratureScheme_Ext_AddFixedRule_R_TQuadRule_TDomain_(R_TQuadRule_TDomain)_R 'BoSSS.Foundation.Quadrature.QuadratureScheme_Ext.AddFixedRule&lt;R,TQuadRule,TDomain&gt;(R, TQuadRule, TDomain).R')  
