#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Quadrature](BoSSS_Foundation_Quadrature.md 'BoSSS.Foundation.Quadrature').[QuadratureScheme_Ext](QuadratureScheme_Ext.md 'BoSSS.Foundation.Quadrature.QuadratureScheme_Ext')
## QuadratureScheme_Ext.AddFixedRuleS&lt;TQuadRule&gt;(CellQuadratureScheme, IEnumerable&lt;TQuadRule&gt;, CellMask[]) Method
adds multiple fixed rules to the quadrature scheme [scheme](QuadratureScheme_Ext_AddFixedRuleS_8ZEJic+tyYJs4xBZ7nnucA.md#BoSSS_Foundation_Quadrature_QuadratureScheme_Ext_AddFixedRuleS_TQuadRule_(BoSSS_Foundation_Quadrature_CellQuadratureScheme_System_Collections_Generic_IEnumerable_TQuadRule__BoSSS_Foundation_Grid_CellMask__)_scheme 'BoSSS.Foundation.Quadrature.QuadratureScheme_Ext.AddFixedRuleS&lt;TQuadRule&gt;(BoSSS.Foundation.Quadrature.CellQuadratureScheme, System.Collections.Generic.IEnumerable&lt;TQuadRule&gt;, BoSSS.Foundation.Grid.CellMask[]).scheme');  
this can be used to explicitly specify a quadrature rule, the choice of the order during the compilation of the scheme  
(see [Compile(IGridData, int)](QuadratureScheme_TQuadRule_TDomain__Compile_ldleghGEu3N2OImHVXIFYg.md 'BoSSS.Foundation.Quadrature.QuadratureScheme&lt;TQuadRule,TDomain&gt;.Compile(BoSSS.Foundation.Grid.IGridData, int)')) will have no effect.  
```csharp
public static BoSSS.Foundation.Quadrature.CellQuadratureScheme AddFixedRuleS<TQuadRule>(this BoSSS.Foundation.Quadrature.CellQuadratureScheme scheme, System.Collections.Generic.IEnumerable<TQuadRule> fixedRules, BoSSS.Foundation.Grid.CellMask[] domain=null)
    where TQuadRule : BoSSS.Foundation.Quadrature.QuadRule;
```
#### Type parameters
<a name='BoSSS_Foundation_Quadrature_QuadratureScheme_Ext_AddFixedRuleS_TQuadRule_(BoSSS_Foundation_Quadrature_CellQuadratureScheme_System_Collections_Generic_IEnumerable_TQuadRule__BoSSS_Foundation_Grid_CellMask__)_TQuadRule'></a>
`TQuadRule`  
  
#### Parameters
<a name='BoSSS_Foundation_Quadrature_QuadratureScheme_Ext_AddFixedRuleS_TQuadRule_(BoSSS_Foundation_Quadrature_CellQuadratureScheme_System_Collections_Generic_IEnumerable_TQuadRule__BoSSS_Foundation_Grid_CellMask__)_scheme'></a>
`scheme` [CellQuadratureScheme](CellQuadratureScheme.md 'BoSSS.Foundation.Quadrature.CellQuadratureScheme')  
  
<a name='BoSSS_Foundation_Quadrature_QuadratureScheme_Ext_AddFixedRuleS_TQuadRule_(BoSSS_Foundation_Quadrature_CellQuadratureScheme_System_Collections_Generic_IEnumerable_TQuadRule__BoSSS_Foundation_Grid_CellMask__)_fixedRules'></a>
`fixedRules` [System.Collections.Generic.IEnumerable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')[TQuadRule](QuadratureScheme_Ext_AddFixedRuleS_8ZEJic+tyYJs4xBZ7nnucA.md#BoSSS_Foundation_Quadrature_QuadratureScheme_Ext_AddFixedRuleS_TQuadRule_(BoSSS_Foundation_Quadrature_CellQuadratureScheme_System_Collections_Generic_IEnumerable_TQuadRule__BoSSS_Foundation_Grid_CellMask__)_TQuadRule 'BoSSS.Foundation.Quadrature.QuadratureScheme_Ext.AddFixedRuleS&lt;TQuadRule&gt;(BoSSS.Foundation.Quadrature.CellQuadratureScheme, System.Collections.Generic.IEnumerable&lt;TQuadRule&gt;, BoSSS.Foundation.Grid.CellMask[]).TQuadRule')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')  
  
<a name='BoSSS_Foundation_Quadrature_QuadratureScheme_Ext_AddFixedRuleS_TQuadRule_(BoSSS_Foundation_Quadrature_CellQuadratureScheme_System_Collections_Generic_IEnumerable_TQuadRule__BoSSS_Foundation_Grid_CellMask__)_domain'></a>
`domain` [CellMask](CellMask.md 'BoSSS.Foundation.Grid.CellMask')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
  
#### Returns
[CellQuadratureScheme](CellQuadratureScheme.md 'BoSSS.Foundation.Quadrature.CellQuadratureScheme')  
