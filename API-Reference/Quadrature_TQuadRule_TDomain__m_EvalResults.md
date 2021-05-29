#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Quadrature](BoSSS_Foundation_Quadrature.md 'BoSSS.Foundation.Quadrature').[Quadrature&lt;TQuadRule,TDomain&gt;](Quadrature_TQuadRule_TDomain_.md 'BoSSS.Foundation.Quadrature.Quadrature&lt;TQuadRule,TDomain&gt;')
## Quadrature&lt;TQuadRule,TDomain&gt;.m_EvalResults Field
results of evaluation<br />  
1st index: quadrature item (cell, edge)<br />  
2nd index: quadrature node <br />  
3rd to ([IntegralCompDim](Quadrature_TQuadRule_TDomain__IntegralCompDim.md 'BoSSS.Foundation.Quadrature.Quadrature&lt;TQuadRule,TDomain&gt;.IntegralCompDim').Length + 2)-th index: integral components  
```csharp
protected MultidimensionalArray m_EvalResults;
```
#### Field Value
[ilPSP.MultidimensionalArray](https://docs.microsoft.com/en-us/dotnet/api/ilPSP.MultidimensionalArray 'ilPSP.MultidimensionalArray')
