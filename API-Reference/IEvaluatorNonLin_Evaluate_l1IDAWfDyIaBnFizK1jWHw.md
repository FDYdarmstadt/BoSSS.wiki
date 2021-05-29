#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation](BoSSS_Foundation.md 'BoSSS.Foundation').[IEvaluatorNonLin](IEvaluatorNonLin.md 'BoSSS.Foundation.IEvaluatorNonLin')
## IEvaluatorNonLin.Evaluate&lt;Tout&gt;(double, double, Tout, double[]) Method
Evaluation call  
```csharp
void Evaluate<Tout>(double alpha, double beta, Tout output, double[] outputBndEdge=null)
    where Tout : System.Collections.Generic.IList<double>;
```
#### Type parameters
<a name='BoSSS_Foundation_IEvaluatorNonLin_Evaluate_Tout_(double_double_Tout_double__)_Tout'></a>
`Tout`  
  
#### Parameters
<a name='BoSSS_Foundation_IEvaluatorNonLin_Evaluate_Tout_(double_double_Tout_double__)_alpha'></a>
`alpha` [System.Double](https://docs.microsoft.com/en-us/dotnet/api/System.Double 'System.Double')  
result scaling
  
<a name='BoSSS_Foundation_IEvaluatorNonLin_Evaluate_Tout_(double_double_Tout_double__)_beta'></a>
`beta` [System.Double](https://docs.microsoft.com/en-us/dotnet/api/System.Double 'System.Double')  
scaling of accumulator
  
<a name='BoSSS_Foundation_IEvaluatorNonLin_Evaluate_Tout_(double_double_Tout_double__)_output'></a>
`output` [Tout](IEvaluatorNonLin_Evaluate_l1IDAWfDyIaBnFizK1jWHw.md#BoSSS_Foundation_IEvaluatorNonLin_Evaluate_Tout_(double_double_Tout_double__)_Tout 'BoSSS.Foundation.IEvaluatorNonLin.Evaluate&lt;Tout&gt;(double, double, Tout, double[]).Tout')  
accumulation buffer
  
<a name='BoSSS_Foundation_IEvaluatorNonLin_Evaluate_Tout_(double_double_Tout_double__)_outputBndEdge'></a>
`outputBndEdge` [System.Double](https://docs.microsoft.com/en-us/dotnet/api/System.Double 'System.Double')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
temporary hack, introduced for Compressible Local-Timestepping solver 
  
