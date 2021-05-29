#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Quadrature](BoSSS_Foundation_Quadrature.md 'BoSSS.Foundation.Quadrature').[Quadrature&lt;TQuadRule,TDomain&gt;](Quadrature_TQuadRule_TDomain_.md 'BoSSS.Foundation.Quadrature.Quadrature&lt;TQuadRule,TDomain&gt;')
## Quadrature&lt;TQuadRule,TDomain&gt;.Del_Evaluate(int, int, TQuadRule, MultidimensionalArray) Delegate
used by [GetQuadrature(int[], IGridData, ICompositeQuadRule&lt;QuadRule&gt;, Del_Evaluate, Del_SaveIntegrationResults, Del_AllocateBuffers, Del_QuadNodesChanged, CoordinateSystem)](CellQuadrature_GetQuadrature_n9HfEBTk2KrSwwaCxbL1Vg.md 'BoSSS.Foundation.Quadrature.CellQuadrature.GetQuadrature(int[], BoSSS.Foundation.Grid.IGridData, BoSSS.Foundation.Quadrature.ICompositeQuadRule&lt;BoSSS.Foundation.Quadrature.QuadRule&gt;, BoSSS.Foundation.Quadrature.Quadrature&lt;BoSSS.Foundation.Quadrature.QuadRule,BoSSS.Foundation.Grid.CellMask&gt;.Del_Evaluate, BoSSS.Foundation.Quadrature.Quadrature&lt;BoSSS.Foundation.Quadrature.QuadRule,BoSSS.Foundation.Grid.CellMask&gt;.Del_SaveIntegrationResults, BoSSS.Foundation.Quadrature.Quadrature&lt;BoSSS.Foundation.Quadrature.QuadRule,BoSSS.Foundation.Grid.CellMask&gt;.Del_AllocateBuffers, BoSSS.Foundation.Quadrature.Quadrature&lt;BoSSS.Foundation.Quadrature.QuadRule,BoSSS.Foundation.Grid.CellMask&gt;.Del_QuadNodesChanged, BoSSS.Foundation.Quadrature.CoordinateSystem)'),  
[GetQuadrature(int[], IGridData, ICompositeQuadRule&lt;QuadRule&gt;, Del_Evaluate, Del_SaveIntegrationResults, Del_AllocateBuffers, Del_QuadNodesChanged, CoordinateSystem)](EdgeQuadrature_GetQuadrature_fDbwVqvOV_MFFq9XQn5cDA.md 'BoSSS.Foundation.Quadrature.EdgeQuadrature.GetQuadrature(int[], BoSSS.Foundation.Grid.IGridData, BoSSS.Foundation.Quadrature.ICompositeQuadRule&lt;BoSSS.Foundation.Quadrature.QuadRule&gt;, BoSSS.Foundation.Quadrature.Quadrature&lt;BoSSS.Foundation.Quadrature.QuadRule,BoSSS.Foundation.Grid.EdgeMask&gt;.Del_Evaluate, BoSSS.Foundation.Quadrature.Quadrature&lt;BoSSS.Foundation.Quadrature.QuadRule,BoSSS.Foundation.Grid.EdgeMask&gt;.Del_SaveIntegrationResults, BoSSS.Foundation.Quadrature.Quadrature&lt;BoSSS.Foundation.Quadrature.QuadRule,BoSSS.Foundation.Grid.EdgeMask&gt;.Del_AllocateBuffers, BoSSS.Foundation.Quadrature.Quadrature&lt;BoSSS.Foundation.Quadrature.QuadRule,BoSSS.Foundation.Grid.EdgeMask&gt;.Del_QuadNodesChanged, BoSSS.Foundation.Quadrature.CoordinateSystem)') and  
[GetQuadrature(int[], IGridData, ICompositeQuadRule&lt;TQuadRule&gt;, Del_Evaluate, Del_SaveIntegrationResults, Del_AllocateBuffers, Del_QuadNodesChanged, CoordinateSystem)](CellBoundaryQuadrature_TQuadRule__GetQuadrature_ZGBLPD8RDNXkLDmKxucPpA.md 'BoSSS.Foundation.Quadrature.CellBoundaryQuadrature&lt;TQuadRule&gt;.GetQuadrature(int[], BoSSS.Foundation.Grid.IGridData, BoSSS.Foundation.Quadrature.ICompositeQuadRule&lt;TQuadRule&gt;, BoSSS.Foundation.Quadrature.Quadrature&lt;TQuadRule,BoSSS.Foundation.Grid.CellMask&gt;.Del_Evaluate, BoSSS.Foundation.Quadrature.Quadrature&lt;TQuadRule,BoSSS.Foundation.Grid.CellMask&gt;.Del_SaveIntegrationResults, BoSSS.Foundation.Quadrature.Quadrature&lt;TQuadRule,BoSSS.Foundation.Grid.CellMask&gt;.Del_AllocateBuffers, BoSSS.Foundation.Quadrature.Quadrature&lt;TQuadRule,BoSSS.Foundation.Grid.CellMask&gt;.Del_QuadNodesChanged, BoSSS.Foundation.Quadrature.CoordinateSystem)')
```csharp
public delegate void Quadrature<TQuadRule,TDomain>.Del_Evaluate(int i0, int Length, TQuadRule rule, ilPSP.MultidimensionalArray EvalResult);
```
#### Type parameters
<a name='BoSSS_Foundation_Quadrature_Quadrature_TQuadRule_TDomain__Del_Evaluate(int_int_TQuadRule_ilPSP_MultidimensionalArray)_TQuadRule'></a>
`TQuadRule`  
  
<a name='BoSSS_Foundation_Quadrature_Quadrature_TQuadRule_TDomain__Del_Evaluate(int_int_TQuadRule_ilPSP_MultidimensionalArray)_TDomain'></a>
`TDomain`  
  
#### Parameters
<a name='BoSSS_Foundation_Quadrature_Quadrature_TQuadRule_TDomain__Del_Evaluate(int_int_TQuadRule_ilPSP_MultidimensionalArray)_i0'></a>
`i0` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
<a name='BoSSS_Foundation_Quadrature_Quadrature_TQuadRule_TDomain__Del_Evaluate(int_int_TQuadRule_ilPSP_MultidimensionalArray)_Length'></a>
`Length` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
<a name='BoSSS_Foundation_Quadrature_Quadrature_TQuadRule_TDomain__Del_Evaluate(int_int_TQuadRule_ilPSP_MultidimensionalArray)_rule'></a>
`rule` [TQuadRule](Quadrature_TQuadRule_TDomain__Del_Evaluate_1_C6iGVesMvQMGauIH3m5g.md#BoSSS_Foundation_Quadrature_Quadrature_TQuadRule_TDomain__Del_Evaluate(int_int_TQuadRule_ilPSP_MultidimensionalArray)_TQuadRule 'BoSSS.Foundation.Quadrature.Quadrature&lt;TQuadRule,TDomain&gt;.Del_Evaluate(int, int, TQuadRule, ilPSP.MultidimensionalArray).TQuadRule')  
  
<a name='BoSSS_Foundation_Quadrature_Quadrature_TQuadRule_TDomain__Del_Evaluate(int_int_TQuadRule_ilPSP_MultidimensionalArray)_EvalResult'></a>
`EvalResult` [ilPSP.MultidimensionalArray](https://docs.microsoft.com/en-us/dotnet/api/ilPSP.MultidimensionalArray 'ilPSP.MultidimensionalArray')  
  
