#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation](BoSSS_Foundation.md 'BoSSS.Foundation')
## IEvaluatorLinear Interface
Evaluation of linear/linearized spatial operators, i.e. matrix assembly.  
```csharp
public interface IEvaluatorLinear :
BoSSS.Foundation.IEvaluator
```

Derived  
&#8627; [InternalBla](ConstantTemporalOperator_InternalBla.md 'BoSSS.Foundation.ConstantTemporalOperator.InternalBla')  
&#8627; [EvaluatorLinear](SpatialOperator_EvaluatorLinear.md 'BoSSS.Foundation.SpatialOperator.EvaluatorLinear')  
&#8627; [FDJacobianBuilder](SpatialOperator_FDJacobianBuilder.md 'BoSSS.Foundation.SpatialOperator.FDJacobianBuilder')  

Implements [IEvaluator](IEvaluator.md 'BoSSS.Foundation.IEvaluator')  

| Methods | |
| :--- | :--- |
| [ComputeAffine&lt;V&gt;(V)](IEvaluatorLinear_ComputeAffine_eyMzrif3zC7IeoIvbmj2nQ.md 'BoSSS.Foundation.IEvaluatorLinear.ComputeAffine&lt;V&gt;(V)') | only the affine part of [ComputeMatrix&lt;M,V&gt;(M, V, double)](IEvaluatorLinear_ComputeMatrix_p_6Qq2V2eckEYzNdER+Dow.md 'BoSSS.Foundation.IEvaluatorLinear.ComputeMatrix&lt;M,V&gt;(M, V, double)') |
| [ComputeMatrix&lt;M,V&gt;(M, V, double)](IEvaluatorLinear_ComputeMatrix_p_6Qq2V2eckEYzNdER+Dow.md 'BoSSS.Foundation.IEvaluatorLinear.ComputeMatrix&lt;M,V&gt;(M, V, double)') | Computation of matrix \f$ \mathcal{M} \f$ *and* affine offset \f$ \tilde{b} \f$; the<br/>DG operator [Owner](IEvaluator_Owner.md 'BoSSS.Foundation.IEvaluator.Owner') is discretized as<br/>\f[<br/>   \mathcal{M} \cdot \tilde{U} + \tilde{b}<br/>\f]<br/>where \f$ \tilde{U} \f$ are the DG coordinates of the trial function.<br/> |
