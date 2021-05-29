#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation](BoSSS_Foundation.md 'BoSSS.Foundation').[IEvaluatorLinear](IEvaluatorLinear.md 'BoSSS.Foundation.IEvaluatorLinear')
## IEvaluatorLinear.ComputeMatrix&lt;M,V&gt;(M, V, double) Method
Computation of matrix \f$ \mathcal{M} \f$ *and* affine offset \f$ \tilde{b} \f$; the  
DG operator [Owner](IEvaluator_Owner.md 'BoSSS.Foundation.IEvaluator.Owner') is discretized as  
\f[  
   \mathcal{M} \cdot \tilde{U} + \tilde{b}  
\f]  
where \f$ \tilde{U} \f$ are the DG coordinates of the trial function.  
```csharp
void ComputeMatrix<M,V>(M Matrix, V AffineOffset, double alpha=1.0)
    where M : ilPSP.LinSolvers.IMutableMatrixEx
    where V : System.Collections.Generic.IList<double>;
```
#### Type parameters
<a name='BoSSS_Foundation_IEvaluatorLinear_ComputeMatrix_M_V_(M_V_double)_M'></a>
`M`  
  
<a name='BoSSS_Foundation_IEvaluatorLinear_ComputeMatrix_M_V_(M_V_double)_V'></a>
`V`  
  
#### Parameters
<a name='BoSSS_Foundation_IEvaluatorLinear_ComputeMatrix_M_V_(M_V_double)_Matrix'></a>
`Matrix` [M](IEvaluatorLinear_ComputeMatrix_p_6Qq2V2eckEYzNdER+Dow.md#BoSSS_Foundation_IEvaluatorLinear_ComputeMatrix_M_V_(M_V_double)_M 'BoSSS.Foundation.IEvaluatorLinear.ComputeMatrix&lt;M,V&gt;(M, V, double).M')  
On entry, some pre-allocated matrix; on exit, the operator matrix, scaled by [alpha](IEvaluatorLinear_ComputeMatrix_p_6Qq2V2eckEYzNdER+Dow.md#BoSSS_Foundation_IEvaluatorLinear_ComputeMatrix_M_V_(M_V_double)_alpha 'BoSSS.Foundation.IEvaluatorLinear.ComputeMatrix&lt;M,V&gt;(M, V, double).alpha'), will be accumulated.  
- [ilPSP.LinSolvers.ISparseMatrix.RowPartitioning](https://docs.microsoft.com/en-us/dotnet/api/ilPSP.LinSolvers.ISparseMatrix.RowPartitioning 'ilPSP.LinSolvers.ISparseMatrix.RowPartitioning') correlates with [CodomainMapping](IEvaluator_CodomainMapping.md 'BoSSS.Foundation.IEvaluator.CodomainMapping').  
- [ilPSP.LinSolvers.ISparseMatrix.ColPartition](https://docs.microsoft.com/en-us/dotnet/api/ilPSP.LinSolvers.ISparseMatrix.ColPartition 'ilPSP.LinSolvers.ISparseMatrix.ColPartition') correlates with [DomainMapping](IEvaluator_DomainMapping.md 'BoSSS.Foundation.IEvaluator.DomainMapping')
  
<a name='BoSSS_Foundation_IEvaluatorLinear_ComputeMatrix_M_V_(M_V_double)_AffineOffset'></a>
`AffineOffset` [V](IEvaluatorLinear_ComputeMatrix_p_6Qq2V2eckEYzNdER+Dow.md#BoSSS_Foundation_IEvaluatorLinear_ComputeMatrix_M_V_(M_V_double)_V 'BoSSS.Foundation.IEvaluatorLinear.ComputeMatrix&lt;M,V&gt;(M, V, double).V')  
On entry, some pre-allocated vector; on exit, the affine vector, scaled by [alpha](IEvaluatorLinear_ComputeMatrix_p_6Qq2V2eckEYzNdER+Dow.md#BoSSS_Foundation_IEvaluatorLinear_ComputeMatrix_M_V_(M_V_double)_alpha 'BoSSS.Foundation.IEvaluatorLinear.ComputeMatrix&lt;M,V&gt;(M, V, double).alpha'), will be accumulated.  
Length correlates with [CodomainMapping](IEvaluator_CodomainMapping.md 'BoSSS.Foundation.IEvaluator.CodomainMapping').  
  
<a name='BoSSS_Foundation_IEvaluatorLinear_ComputeMatrix_M_V_(M_V_double)_alpha'></a>
`alpha` [System.Double](https://docs.microsoft.com/en-us/dotnet/api/System.Double 'System.Double')  
scaling factor   
  
