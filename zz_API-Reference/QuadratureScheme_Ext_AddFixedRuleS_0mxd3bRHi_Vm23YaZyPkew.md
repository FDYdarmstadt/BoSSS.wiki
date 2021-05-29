#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Quadrature](BoSSS_Foundation_Quadrature.md 'BoSSS.Foundation.Quadrature').[QuadratureScheme_Ext](QuadratureScheme_Ext.md 'BoSSS.Foundation.Quadrature.QuadratureScheme_Ext')
## QuadratureScheme_Ext.AddFixedRuleS&lt;R,TQuadRule,TDomain&gt;(R, IEnumerable&lt;TQuadRule&gt;, TDomain[]) Method
adds multiple fixed rules to the quadrature scheme [scheme](QuadratureScheme_Ext_AddFixedRuleS_0mxd3bRHi_Vm23YaZyPkew.md#BoSSS_Foundation_Quadrature_QuadratureScheme_Ext_AddFixedRuleS_R_TQuadRule_TDomain_(R_System_Collections_Generic_IEnumerable_TQuadRule__TDomain__)_scheme 'BoSSS.Foundation.Quadrature.QuadratureScheme_Ext.AddFixedRuleS&lt;R,TQuadRule,TDomain&gt;(R, System.Collections.Generic.IEnumerable&lt;TQuadRule&gt;, TDomain[]).scheme');  
this can be used to explicitly specify a quadrature rule, the choice of the order during the compilation of the scheme  
(see [Compile(IGridData, int)](QuadratureScheme_TQuadRule_TDomain__Compile_ldleghGEu3N2OImHVXIFYg.md 'BoSSS.Foundation.Quadrature.QuadratureScheme&lt;TQuadRule,TDomain&gt;.Compile(BoSSS.Foundation.Grid.IGridData, int)')) will have no effect.  
```csharp
public static R AddFixedRuleS<R,TQuadRule,TDomain>(this R scheme, System.Collections.Generic.IEnumerable<TQuadRule> fixedRules, TDomain[] domain=null)
    where R : BoSSS.Foundation.Quadrature.QuadratureScheme<TQuadRule, TDomain>
    where TQuadRule : BoSSS.Foundation.Quadrature.QuadRule
    where TDomain : BoSSS.Foundation.Grid.ExecutionMask;
```
#### Type parameters
<a name='BoSSS_Foundation_Quadrature_QuadratureScheme_Ext_AddFixedRuleS_R_TQuadRule_TDomain_(R_System_Collections_Generic_IEnumerable_TQuadRule__TDomain__)_R'></a>
`R`  
  
<a name='BoSSS_Foundation_Quadrature_QuadratureScheme_Ext_AddFixedRuleS_R_TQuadRule_TDomain_(R_System_Collections_Generic_IEnumerable_TQuadRule__TDomain__)_TQuadRule'></a>
`TQuadRule`  
  
<a name='BoSSS_Foundation_Quadrature_QuadratureScheme_Ext_AddFixedRuleS_R_TQuadRule_TDomain_(R_System_Collections_Generic_IEnumerable_TQuadRule__TDomain__)_TDomain'></a>
`TDomain`  
  
#### Parameters
<a name='BoSSS_Foundation_Quadrature_QuadratureScheme_Ext_AddFixedRuleS_R_TQuadRule_TDomain_(R_System_Collections_Generic_IEnumerable_TQuadRule__TDomain__)_scheme'></a>
`scheme` [R](QuadratureScheme_Ext_AddFixedRuleS_0mxd3bRHi_Vm23YaZyPkew.md#BoSSS_Foundation_Quadrature_QuadratureScheme_Ext_AddFixedRuleS_R_TQuadRule_TDomain_(R_System_Collections_Generic_IEnumerable_TQuadRule__TDomain__)_R 'BoSSS.Foundation.Quadrature.QuadratureScheme_Ext.AddFixedRuleS&lt;R,TQuadRule,TDomain&gt;(R, System.Collections.Generic.IEnumerable&lt;TQuadRule&gt;, TDomain[]).R')  
  
<a name='BoSSS_Foundation_Quadrature_QuadratureScheme_Ext_AddFixedRuleS_R_TQuadRule_TDomain_(R_System_Collections_Generic_IEnumerable_TQuadRule__TDomain__)_fixedRules'></a>
`fixedRules` [System.Collections.Generic.IEnumerable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')[TQuadRule](QuadratureScheme_Ext_AddFixedRuleS_0mxd3bRHi_Vm23YaZyPkew.md#BoSSS_Foundation_Quadrature_QuadratureScheme_Ext_AddFixedRuleS_R_TQuadRule_TDomain_(R_System_Collections_Generic_IEnumerable_TQuadRule__TDomain__)_TQuadRule 'BoSSS.Foundation.Quadrature.QuadratureScheme_Ext.AddFixedRuleS&lt;R,TQuadRule,TDomain&gt;(R, System.Collections.Generic.IEnumerable&lt;TQuadRule&gt;, TDomain[]).TQuadRule')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')  
  
<a name='BoSSS_Foundation_Quadrature_QuadratureScheme_Ext_AddFixedRuleS_R_TQuadRule_TDomain_(R_System_Collections_Generic_IEnumerable_TQuadRule__TDomain__)_domain'></a>
`domain` [TDomain](QuadratureScheme_Ext_AddFixedRuleS_0mxd3bRHi_Vm23YaZyPkew.md#BoSSS_Foundation_Quadrature_QuadratureScheme_Ext_AddFixedRuleS_R_TQuadRule_TDomain_(R_System_Collections_Generic_IEnumerable_TQuadRule__TDomain__)_TDomain 'BoSSS.Foundation.Quadrature.QuadratureScheme_Ext.AddFixedRuleS&lt;R,TQuadRule,TDomain&gt;(R, System.Collections.Generic.IEnumerable&lt;TQuadRule&gt;, TDomain[]).TDomain')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
  
#### Returns
[R](QuadratureScheme_Ext_AddFixedRuleS_0mxd3bRHi_Vm23YaZyPkew.md#BoSSS_Foundation_Quadrature_QuadratureScheme_Ext_AddFixedRuleS_R_TQuadRule_TDomain_(R_System_Collections_Generic_IEnumerable_TQuadRule__TDomain__)_R 'BoSSS.Foundation.Quadrature.QuadratureScheme_Ext.AddFixedRuleS&lt;R,TQuadRule,TDomain&gt;(R, System.Collections.Generic.IEnumerable&lt;TQuadRule&gt;, TDomain[]).R')  
