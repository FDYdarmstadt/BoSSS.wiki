#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation](BoSSS_Foundation.md 'BoSSS.Foundation').[SpatialOperator](SpatialOperator.md 'BoSSS.Foundation.SpatialOperator')
## SpatialOperator.EvaluatorLinear Class
matrix assembly for linear or linearized operators  
```csharp
protected class SpatialOperator.EvaluatorLinear : BoSSS.Foundation.SpatialOperator.EvaluatorBase,
BoSSS.Foundation.IEvaluatorLinear,
BoSSS.Foundation.IEvaluator
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; [EvaluatorBase](SpatialOperator_EvaluatorBase.md 'BoSSS.Foundation.SpatialOperator.EvaluatorBase') &#129106; EvaluatorLinear  

Implements [IEvaluatorLinear](IEvaluatorLinear.md 'BoSSS.Foundation.IEvaluatorLinear'), [IEvaluator](IEvaluator.md 'BoSSS.Foundation.IEvaluator')  

| Constructors | |
| :--- | :--- |
| [EvaluatorLinear(SpatialOperator, UnsetteledCoordinateMapping, IList&lt;DGField&gt;, UnsetteledCoordinateMapping, ICompositeQuadRule&lt;QuadRule&gt;, ICompositeQuadRule&lt;QuadRule&gt;)](SpatialOperator_EvaluatorLinear__ctor_KnQjje_si9TrqBOnMmSWtA.md 'BoSSS.Foundation.SpatialOperator.EvaluatorLinear.EvaluatorLinear(BoSSS.Foundation.SpatialOperator, BoSSS.Foundation.UnsetteledCoordinateMapping, System.Collections.Generic.IList&lt;BoSSS.Foundation.DGField&gt;, BoSSS.Foundation.UnsetteledCoordinateMapping, BoSSS.Foundation.Quadrature.ICompositeQuadRule&lt;BoSSS.Foundation.Quadrature.QuadRule&gt;, BoSSS.Foundation.Quadrature.ICompositeQuadRule&lt;BoSSS.Foundation.Quadrature.QuadRule&gt;)') | Not for direct user interaction<br/> |

| Fields | |
| :--- | :--- |
| [edgeRule](SpatialOperator_EvaluatorLinear_edgeRule.md 'BoSSS.Foundation.SpatialOperator.EvaluatorLinear.edgeRule') | Quadrature rule used for edge integration<br/> |
| [volRule](SpatialOperator_EvaluatorLinear_volRule.md 'BoSSS.Foundation.SpatialOperator.EvaluatorLinear.volRule') | quadrature rule used for volume integration<br/> |

| Methods | |
| :--- | :--- |
| [ComputeAffine&lt;V&gt;(V)](SpatialOperator_EvaluatorLinear_ComputeAffine_6aAu6J3gfImxlbN6T1lqog.md 'BoSSS.Foundation.SpatialOperator.EvaluatorLinear.ComputeAffine&lt;V&gt;(V)') | For the operator linearization <br/>\f[<br/>   \mathcal{M} U + \mathcal{B}<br/>\f]<br/>this computes only the vector \f$ \mathcal{B} \f$<br/> |
| [ComputeMatrix&lt;M,V&gt;(M, V, double)](SpatialOperator_EvaluatorLinear_ComputeMatrix_WSzNvXB8MQNJP3LYGOcCfw.md 'BoSSS.Foundation.SpatialOperator.EvaluatorLinear.ComputeMatrix&lt;M,V&gt;(M, V, double)') | computes a linearization of the operator in the form <br/>\f[<br/>   \mathcal{M} U + \mathcal{B}.<br/>\f]<br/> |
| [GetTrxFields()](SpatialOperator_EvaluatorLinear_GetTrxFields().md 'BoSSS.Foundation.SpatialOperator.EvaluatorLinear.GetTrxFields()') | returns parameter fields<br/> |
| [Internal_ComputeMatrixEx&lt;M,V&gt;(M, V, bool, double)](SpatialOperator_EvaluatorLinear_Internal_ComputeMatrixEx_x6KMtJGnjGZmIHNhsDKQEw.md 'BoSSS.Foundation.SpatialOperator.EvaluatorLinear.Internal_ComputeMatrixEx&lt;M,V&gt;(M, V, bool, double)') | matrix evaluation<br/> |
