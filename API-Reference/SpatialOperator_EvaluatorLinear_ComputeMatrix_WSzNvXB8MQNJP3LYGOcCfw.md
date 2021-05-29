#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation](BoSSS_Foundation.md 'BoSSS.Foundation').[SpatialOperator](SpatialOperator.md 'BoSSS.Foundation.SpatialOperator').[EvaluatorLinear](SpatialOperator_EvaluatorLinear.md 'BoSSS.Foundation.SpatialOperator.EvaluatorLinear')
## SpatialOperator.EvaluatorLinear.ComputeMatrix&lt;M,V&gt;(M, V, double) Method
computes a linearization of the operator in the form   
\f[  
   \mathcal{M} U + \mathcal{B}.  
\f]  
```csharp
public void ComputeMatrix<M,V>(M Matrix, V AffineOffset, double alpha=1.0)
    where M : ilPSP.LinSolvers.IMutableMatrixEx
    where V : System.Collections.Generic.IList<double>;
```
#### Type parameters
<a name='BoSSS_Foundation_SpatialOperator_EvaluatorLinear_ComputeMatrix_M_V_(M_V_double)_M'></a>
`M`  
  
<a name='BoSSS_Foundation_SpatialOperator_EvaluatorLinear_ComputeMatrix_M_V_(M_V_double)_V'></a>
`V`  
  
#### Parameters
<a name='BoSSS_Foundation_SpatialOperator_EvaluatorLinear_ComputeMatrix_M_V_(M_V_double)_Matrix'></a>
`Matrix` [M](SpatialOperator_EvaluatorLinear_ComputeMatrix_WSzNvXB8MQNJP3LYGOcCfw.md#BoSSS_Foundation_SpatialOperator_EvaluatorLinear_ComputeMatrix_M_V_(M_V_double)_M 'BoSSS.Foundation.SpatialOperator.EvaluatorLinear.ComputeMatrix&lt;M,V&gt;(M, V, double).M')  
Output, the operator matrix, scaled by [alpha](SpatialOperator_EvaluatorLinear_ComputeMatrix_WSzNvXB8MQNJP3LYGOcCfw.md#BoSSS_Foundation_SpatialOperator_EvaluatorLinear_ComputeMatrix_M_V_(M_V_double)_alpha 'BoSSS.Foundation.SpatialOperator.EvaluatorLinear.ComputeMatrix&lt;M,V&gt;(M, V, double).alpha'), is accumulated here  
  
<a name='BoSSS_Foundation_SpatialOperator_EvaluatorLinear_ComputeMatrix_M_V_(M_V_double)_AffineOffset'></a>
`AffineOffset` [V](SpatialOperator_EvaluatorLinear_ComputeMatrix_WSzNvXB8MQNJP3LYGOcCfw.md#BoSSS_Foundation_SpatialOperator_EvaluatorLinear_ComputeMatrix_M_V_(M_V_double)_V 'BoSSS.Foundation.SpatialOperator.EvaluatorLinear.ComputeMatrix&lt;M,V&gt;(M, V, double).V')  
Output, the affine part of the operator linearization, scaled by [alpha](SpatialOperator_EvaluatorLinear_ComputeMatrix_WSzNvXB8MQNJP3LYGOcCfw.md#BoSSS_Foundation_SpatialOperator_EvaluatorLinear_ComputeMatrix_M_V_(M_V_double)_alpha 'BoSSS.Foundation.SpatialOperator.EvaluatorLinear.ComputeMatrix&lt;M,V&gt;(M, V, double).alpha'), is accumulated here  
  
<a name='BoSSS_Foundation_SpatialOperator_EvaluatorLinear_ComputeMatrix_M_V_(M_V_double)_alpha'></a>
`alpha` [System.Double](https://docs.microsoft.com/en-us/dotnet/api/System.Double 'System.Double')  
scaling factor  
  

Implements [ComputeMatrix<M,V>(M, V, double)](IEvaluatorLinear_ComputeMatrix_p_6Qq2V2eckEYzNdER+Dow.md 'BoSSS.Foundation.IEvaluatorLinear.ComputeMatrix&lt;M,V&gt;(M, V, double)')  
