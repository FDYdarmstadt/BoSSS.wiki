#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Quadrature](BoSSS_Foundation_Quadrature.md 'BoSSS.Foundation.Quadrature').[Quadrature&lt;TQuadRule,TDomain&gt;](Quadrature_TQuadRule_TDomain_.md 'BoSSS.Foundation.Quadrature.Quadrature&lt;TQuadRule,TDomain&gt;')
## Quadrature&lt;TQuadRule,TDomain&gt;.SaveIntegrationResults(int, int, MultidimensionalArray) Method
4th (and final) phase of quadrature: save the results somewhere;  
Override this method to write the results of the quadrature from temporary buffers  
to wherever they belong  
```csharp
protected virtual void SaveIntegrationResults(int i0, int Length, ilPSP.MultidimensionalArray ResultsOfIntegration);
```
#### Parameters
<a name='BoSSS_Foundation_Quadrature_Quadrature_TQuadRule_TDomain__SaveIntegrationResults(int_int_ilPSP_MultidimensionalArray)_i0'></a>
`i0` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
local index of first cell or edge
  
<a name='BoSSS_Foundation_Quadrature_Quadrature_TQuadRule_TDomain__SaveIntegrationResults(int_int_ilPSP_MultidimensionalArray)_Length'></a>
`Length` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
number of cells or edges to process
  
<a name='BoSSS_Foundation_Quadrature_Quadrature_TQuadRule_TDomain__SaveIntegrationResults(int_int_ilPSP_MultidimensionalArray)_ResultsOfIntegration'></a>
`ResultsOfIntegration` [ilPSP.MultidimensionalArray](https://docs.microsoft.com/en-us/dotnet/api/ilPSP.MultidimensionalArray 'ilPSP.MultidimensionalArray')  
1st index: local cell or edge index minus [i0](Quadrature_TQuadRule_TDomain__SaveIntegrationResults_cR4AjLMY43Y0kOANoMzd6g.md#BoSSS_Foundation_Quadrature_Quadrature_TQuadRule_TDomain__SaveIntegrationResults(int_int_ilPSP_MultidimensionalArray)_i0 'BoSSS.Foundation.Quadrature.Quadrature&lt;TQuadRule,TDomain&gt;.SaveIntegrationResults(int, int, ilPSP.MultidimensionalArray).i0');  
2nd to ([IntegralCompDim](Quadrature_TQuadRule_TDomain__IntegralCompDim.md 'BoSSS.Foundation.Quadrature.Quadrature&lt;TQuadRule,TDomain&gt;.IntegralCompDim').Length + 1)-th index:  integral component;  
  
