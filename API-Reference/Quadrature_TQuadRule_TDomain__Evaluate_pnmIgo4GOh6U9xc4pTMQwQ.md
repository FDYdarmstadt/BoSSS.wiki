#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Quadrature](BoSSS_Foundation_Quadrature.md 'BoSSS.Foundation.Quadrature').[Quadrature&lt;TQuadRule,TDomain&gt;](Quadrature_TQuadRule_TDomain_.md 'BoSSS.Foundation.Quadrature.Quadrature&lt;TQuadRule,TDomain&gt;')
## Quadrature&lt;TQuadRule,TDomain&gt;.Evaluate(int, int, TQuadRule, MultidimensionalArray) Method
3rd phase of quadrature: vectorized evaluation of the integrand.  
Override this method to implement the integrand;  
```csharp
protected virtual void Evaluate(int i0, int Length, TQuadRule rule, ilPSP.MultidimensionalArray EvalResult);
```
#### Parameters
<a name='BoSSS_Foundation_Quadrature_Quadrature_TQuadRule_TDomain__Evaluate(int_int_TQuadRule_ilPSP_MultidimensionalArray)_i0'></a>
`i0` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
local index of first cell or edge
  
<a name='BoSSS_Foundation_Quadrature_Quadrature_TQuadRule_TDomain__Evaluate(int_int_TQuadRule_ilPSP_MultidimensionalArray)_Length'></a>
`Length` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
number of cells or edges to process
  
<a name='BoSSS_Foundation_Quadrature_Quadrature_TQuadRule_TDomain__Evaluate(int_int_TQuadRule_ilPSP_MultidimensionalArray)_rule'></a>
`rule` [TQuadRule](Quadrature_TQuadRule_TDomain_.md#BoSSS_Foundation_Quadrature_Quadrature_TQuadRule_TDomain__TQuadRule 'BoSSS.Foundation.Quadrature.Quadrature&lt;TQuadRule,TDomain&gt;.TQuadRule')  
  
<a name='BoSSS_Foundation_Quadrature_Quadrature_TQuadRule_TDomain__Evaluate(int_int_TQuadRule_ilPSP_MultidimensionalArray)_EvalResult'></a>
`EvalResult` [ilPSP.MultidimensionalArray](https://docs.microsoft.com/en-us/dotnet/api/ilPSP.MultidimensionalArray 'ilPSP.MultidimensionalArray')  
On exit, the result of the integrand evaluation.  
Implementers can expect a cleared array, i.e. all entries are 0.0.  
 - 1st index: local cell or edge index minus [i0](Quadrature_TQuadRule_TDomain__Evaluate_pnmIgo4GOh6U9xc4pTMQwQ.md#BoSSS_Foundation_Quadrature_Quadrature_TQuadRule_TDomain__Evaluate(int_int_TQuadRule_ilPSP_MultidimensionalArray)_i0 'BoSSS.Foundation.Quadrature.Quadrature&lt;TQuadRule,TDomain&gt;.Evaluate(int, int, TQuadRule, ilPSP.MultidimensionalArray).i0');  
 - 2nd index: Node Index;<br />  
 - 3rd to ([IntegralCompDim](Quadrature_TQuadRule_TDomain__IntegralCompDim.md 'BoSSS.Foundation.Quadrature.Quadrature&lt;TQuadRule,TDomain&gt;.IntegralCompDim').Length + 2)-th index: integral component;  
  
