#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Quadrature](BoSSS_Foundation_Quadrature.md 'BoSSS.Foundation.Quadrature').[QuadratureScheme_Ext](QuadratureScheme_Ext.md 'BoSSS.Foundation.Quadrature.QuadratureScheme_Ext')
## QuadratureScheme_Ext.ToTextFileEdge&lt;TQuadRule,TDomain&gt;(IQuadratureScheme&lt;TQuadRule,TDomain&gt;, IGridData, int, string) Method
Save Quadrule nodes on edge as .txt file  
```csharp
public static void ToTextFileEdge<TQuadRule,TDomain>(this BoSSS.Foundation.Quadrature.IQuadratureScheme<TQuadRule,TDomain> scheme, BoSSS.Foundation.Grid.IGridData grid, int quadOrder=3, string name="QuadratureNodes.txt")
    where TQuadRule : BoSSS.Foundation.Quadrature.QuadRule
    where TDomain : BoSSS.Foundation.Grid.ExecutionMask;
```
#### Type parameters
<a name='BoSSS_Foundation_Quadrature_QuadratureScheme_Ext_ToTextFileEdge_TQuadRule_TDomain_(BoSSS_Foundation_Quadrature_IQuadratureScheme_TQuadRule_TDomain__BoSSS_Foundation_Grid_IGridData_int_string)_TQuadRule'></a>
`TQuadRule`  
  
<a name='BoSSS_Foundation_Quadrature_QuadratureScheme_Ext_ToTextFileEdge_TQuadRule_TDomain_(BoSSS_Foundation_Quadrature_IQuadratureScheme_TQuadRule_TDomain__BoSSS_Foundation_Grid_IGridData_int_string)_TDomain'></a>
`TDomain`  
  
#### Parameters
<a name='BoSSS_Foundation_Quadrature_QuadratureScheme_Ext_ToTextFileEdge_TQuadRule_TDomain_(BoSSS_Foundation_Quadrature_IQuadratureScheme_TQuadRule_TDomain__BoSSS_Foundation_Grid_IGridData_int_string)_scheme'></a>
`scheme` [BoSSS.Foundation.Quadrature.IQuadratureScheme&lt;](IQuadratureScheme_TQuadRule_TDomain_.md 'BoSSS.Foundation.Quadrature.IQuadratureScheme&lt;TQuadRule,TDomain&gt;')[TQuadRule](QuadratureScheme_Ext_ToTextFileEdge_r3JGno_T9AYJj0kBGwJZYQ.md#BoSSS_Foundation_Quadrature_QuadratureScheme_Ext_ToTextFileEdge_TQuadRule_TDomain_(BoSSS_Foundation_Quadrature_IQuadratureScheme_TQuadRule_TDomain__BoSSS_Foundation_Grid_IGridData_int_string)_TQuadRule 'BoSSS.Foundation.Quadrature.QuadratureScheme_Ext.ToTextFileEdge&lt;TQuadRule,TDomain&gt;(BoSSS.Foundation.Quadrature.IQuadratureScheme&lt;TQuadRule,TDomain&gt;, BoSSS.Foundation.Grid.IGridData, int, string).TQuadRule')[,](IQuadratureScheme_TQuadRule_TDomain_.md 'BoSSS.Foundation.Quadrature.IQuadratureScheme&lt;TQuadRule,TDomain&gt;')[TDomain](QuadratureScheme_Ext_ToTextFileEdge_r3JGno_T9AYJj0kBGwJZYQ.md#BoSSS_Foundation_Quadrature_QuadratureScheme_Ext_ToTextFileEdge_TQuadRule_TDomain_(BoSSS_Foundation_Quadrature_IQuadratureScheme_TQuadRule_TDomain__BoSSS_Foundation_Grid_IGridData_int_string)_TDomain 'BoSSS.Foundation.Quadrature.QuadratureScheme_Ext.ToTextFileEdge&lt;TQuadRule,TDomain&gt;(BoSSS.Foundation.Quadrature.IQuadratureScheme&lt;TQuadRule,TDomain&gt;, BoSSS.Foundation.Grid.IGridData, int, string).TDomain')[&gt;](IQuadratureScheme_TQuadRule_TDomain_.md 'BoSSS.Foundation.Quadrature.IQuadratureScheme&lt;TQuadRule,TDomain&gt;')  
  
<a name='BoSSS_Foundation_Quadrature_QuadratureScheme_Ext_ToTextFileEdge_TQuadRule_TDomain_(BoSSS_Foundation_Quadrature_IQuadratureScheme_TQuadRule_TDomain__BoSSS_Foundation_Grid_IGridData_int_string)_grid'></a>
`grid` [IGridData](IGridData.md 'BoSSS.Foundation.Grid.IGridData')  
  
<a name='BoSSS_Foundation_Quadrature_QuadratureScheme_Ext_ToTextFileEdge_TQuadRule_TDomain_(BoSSS_Foundation_Quadrature_IQuadratureScheme_TQuadRule_TDomain__BoSSS_Foundation_Grid_IGridData_int_string)_quadOrder'></a>
`quadOrder` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
<a name='BoSSS_Foundation_Quadrature_QuadratureScheme_Ext_ToTextFileEdge_TQuadRule_TDomain_(BoSSS_Foundation_Quadrature_IQuadratureScheme_TQuadRule_TDomain__BoSSS_Foundation_Grid_IGridData_int_string)_name'></a>
`name` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
  
