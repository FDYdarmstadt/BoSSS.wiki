#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation](BoSSS_Foundation.md 'BoSSS.Foundation').[SpatialOperator](SpatialOperator.md 'BoSSS.Foundation.SpatialOperator').[EvaluatorNonLin](SpatialOperator_EvaluatorNonLin.md 'BoSSS.Foundation.SpatialOperator.EvaluatorNonLin')
## SpatialOperator.EvaluatorNonLin.RestrictQr(ICompositeQuadRule&lt;QuadRule&gt;, EdgeMask) Method
Removes all edes from a quadrature rule [Qr](SpatialOperator_EvaluatorNonLin_RestrictQr_2GSJAYf2QvUQdWyu8gyHyw.md#BoSSS_Foundation_SpatialOperator_EvaluatorNonLin_RestrictQr(BoSSS_Foundation_Quadrature_ICompositeQuadRule_BoSSS_Foundation_Quadrature_QuadRule__BoSSS_Foundation_Grid_EdgeMask)_Qr 'BoSSS.Foundation.SpatialOperator.EvaluatorNonLin.RestrictQr(BoSSS.Foundation.Quadrature.ICompositeQuadRule&lt;BoSSS.Foundation.Quadrature.QuadRule&gt;, BoSSS.Foundation.Grid.EdgeMask).Qr') which are not contained in the mask [Restriction](SpatialOperator_EvaluatorNonLin_RestrictQr_2GSJAYf2QvUQdWyu8gyHyw.md#BoSSS_Foundation_SpatialOperator_EvaluatorNonLin_RestrictQr(BoSSS_Foundation_Quadrature_ICompositeQuadRule_BoSSS_Foundation_Quadrature_QuadRule__BoSSS_Foundation_Grid_EdgeMask)_Restriction 'BoSSS.Foundation.SpatialOperator.EvaluatorNonLin.RestrictQr(BoSSS.Foundation.Quadrature.ICompositeQuadRule&lt;BoSSS.Foundation.Quadrature.QuadRule&gt;, BoSSS.Foundation.Grid.EdgeMask).Restriction')
```csharp
private static BoSSS.Foundation.Quadrature.ICompositeQuadRule<BoSSS.Foundation.Quadrature.QuadRule> RestrictQr(BoSSS.Foundation.Quadrature.ICompositeQuadRule<BoSSS.Foundation.Quadrature.QuadRule> Qr, BoSSS.Foundation.Grid.EdgeMask Restriction);
```
#### Parameters
<a name='BoSSS_Foundation_SpatialOperator_EvaluatorNonLin_RestrictQr(BoSSS_Foundation_Quadrature_ICompositeQuadRule_BoSSS_Foundation_Quadrature_QuadRule__BoSSS_Foundation_Grid_EdgeMask)_Qr'></a>
`Qr` [BoSSS.Foundation.Quadrature.ICompositeQuadRule&lt;](ICompositeQuadRule_TQuadRule_.md 'BoSSS.Foundation.Quadrature.ICompositeQuadRule&lt;TQuadRule&gt;')[QuadRule](QuadRule.md 'BoSSS.Foundation.Quadrature.QuadRule')[&gt;](ICompositeQuadRule_TQuadRule_.md 'BoSSS.Foundation.Quadrature.ICompositeQuadRule&lt;TQuadRule&gt;')  
  
<a name='BoSSS_Foundation_SpatialOperator_EvaluatorNonLin_RestrictQr(BoSSS_Foundation_Quadrature_ICompositeQuadRule_BoSSS_Foundation_Quadrature_QuadRule__BoSSS_Foundation_Grid_EdgeMask)_Restriction'></a>
`Restriction` [EdgeMask](EdgeMask.md 'BoSSS.Foundation.Grid.EdgeMask')  
  
#### Returns
[BoSSS.Foundation.Quadrature.ICompositeQuadRule&lt;](ICompositeQuadRule_TQuadRule_.md 'BoSSS.Foundation.Quadrature.ICompositeQuadRule&lt;TQuadRule&gt;')[QuadRule](QuadRule.md 'BoSSS.Foundation.Quadrature.QuadRule')[&gt;](ICompositeQuadRule_TQuadRule_.md 'BoSSS.Foundation.Quadrature.ICompositeQuadRule&lt;TQuadRule&gt;')  
### Remarks
Brute-force implementation, not very sophisticated; should be ok for now.  
