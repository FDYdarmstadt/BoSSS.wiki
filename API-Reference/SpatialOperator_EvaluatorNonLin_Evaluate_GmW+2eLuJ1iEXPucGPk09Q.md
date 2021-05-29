#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation](BoSSS_Foundation.md 'BoSSS.Foundation').[SpatialOperator](SpatialOperator.md 'BoSSS.Foundation.SpatialOperator').[EvaluatorNonLin](SpatialOperator_EvaluatorNonLin.md 'BoSSS.Foundation.SpatialOperator.EvaluatorNonLin')
## SpatialOperator.EvaluatorNonLin.Evaluate&lt;Tout&gt;(double, double, Tout, double[]) Method
evaluates the differential operator ([Owner](https://docs.microsoft.com/en-us/dotnet/api/Owner 'Owner'))  
for the domain variables/fields in [DomainMapping](https://docs.microsoft.com/en-us/dotnet/api/DomainMapping 'DomainMapping'), i.e.  
performs the operation  
[output](SpatialOperator_EvaluatorNonLin_Evaluate_GmW+2eLuJ1iEXPucGPk09Q.md#BoSSS_Foundation_SpatialOperator_EvaluatorNonLin_Evaluate_Tout_(double_double_Tout_double__)_output 'BoSSS.Foundation.SpatialOperator.EvaluatorNonLin.Evaluate&lt;Tout&gt;(double, double, Tout, double[]).output') = [output](SpatialOperator_EvaluatorNonLin_Evaluate_GmW+2eLuJ1iEXPucGPk09Q.md#BoSSS_Foundation_SpatialOperator_EvaluatorNonLin_Evaluate_Tout_(double_double_Tout_double__)_output 'BoSSS.Foundation.SpatialOperator.EvaluatorNonLin.Evaluate&lt;Tout&gt;(double, double, Tout, double[]).output')*[beta](SpatialOperator_EvaluatorNonLin_Evaluate_GmW+2eLuJ1iEXPucGPk09Q.md#BoSSS_Foundation_SpatialOperator_EvaluatorNonLin_Evaluate_Tout_(double_double_Tout_double__)_beta 'BoSSS.Foundation.SpatialOperator.EvaluatorNonLin.Evaluate&lt;Tout&gt;(double, double, Tout, double[]).beta') + Op(%)*[alpha](SpatialOperator_EvaluatorNonLin_Evaluate_GmW+2eLuJ1iEXPucGPk09Q.md#BoSSS_Foundation_SpatialOperator_EvaluatorNonLin_Evaluate_Tout_(double_double_Tout_double__)_alpha 'BoSSS.Foundation.SpatialOperator.EvaluatorNonLin.Evaluate&lt;Tout&gt;(double, double, Tout, double[]).alpha')
```csharp
public void Evaluate<Tout>(double alpha, double beta, Tout output, double[] outputBndEdge=null)
    where Tout : System.Collections.Generic.IList<double>;
```
#### Type parameters
<a name='BoSSS_Foundation_SpatialOperator_EvaluatorNonLin_Evaluate_Tout_(double_double_Tout_double__)_Tout'></a>
`Tout`  
  
#### Parameters
<a name='BoSSS_Foundation_SpatialOperator_EvaluatorNonLin_Evaluate_Tout_(double_double_Tout_double__)_alpha'></a>
`alpha` [System.Double](https://docs.microsoft.com/en-us/dotnet/api/System.Double 'System.Double')  
scaling of the operator;  
  
<a name='BoSSS_Foundation_SpatialOperator_EvaluatorNonLin_Evaluate_Tout_(double_double_Tout_double__)_beta'></a>
`beta` [System.Double](https://docs.microsoft.com/en-us/dotnet/api/System.Double 'System.Double')  
scaling applied to the accumulator;   
  
<a name='BoSSS_Foundation_SpatialOperator_EvaluatorNonLin_Evaluate_Tout_(double_double_Tout_double__)_output'></a>
`output` [Tout](SpatialOperator_EvaluatorNonLin_Evaluate_GmW+2eLuJ1iEXPucGPk09Q.md#BoSSS_Foundation_SpatialOperator_EvaluatorNonLin_Evaluate_Tout_(double_double_Tout_double__)_Tout 'BoSSS.Foundation.SpatialOperator.EvaluatorNonLin.Evaluate&lt;Tout&gt;(double, double, Tout, double[]).Tout')  
(output):   
The result of the operator evaluation,  
multiplied by [alpha](SpatialOperator_EvaluatorNonLin_Evaluate_GmW+2eLuJ1iEXPucGPk09Q.md#BoSSS_Foundation_SpatialOperator_EvaluatorNonLin_Evaluate_Tout_(double_double_Tout_double__)_alpha 'BoSSS.Foundation.SpatialOperator.EvaluatorNonLin.Evaluate&lt;Tout&gt;(double, double, Tout, double[]).alpha'),  
is <b>ACCUMULATED</b> here;  
It's up to the user to ensure that this array is initialized to 0.0,  
if necessary;  
Indices into this vector are computed according to [CodomainMapping](https://docs.microsoft.com/en-us/dotnet/api/CodomainMapping 'CodomainMapping');  
  
<a name='BoSSS_Foundation_SpatialOperator_EvaluatorNonLin_Evaluate_Tout_(double_double_Tout_double__)_outputBndEdge'></a>
`outputBndEdge` [System.Double](https://docs.microsoft.com/en-us/dotnet/api/System.Double 'System.Double')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
Some additional output vector for boundary fluxes, used only by the local time stepping  
  

Implements [Evaluate<Tout>(double, double, Tout, double[])](IEvaluatorNonLin_Evaluate_l1IDAWfDyIaBnFizK1jWHw.md 'BoSSS.Foundation.IEvaluatorNonLin.Evaluate&lt;Tout&gt;(double, double, Tout, double[])')  
### Remarks
This operation invokes MPI communication if [MPITtransceive](IEvaluator_MPITtransceive.md 'BoSSS.Foundation.IEvaluator.MPITtransceive') is set to true: values of external cells are updated before  
fluxes are evaluated;  
