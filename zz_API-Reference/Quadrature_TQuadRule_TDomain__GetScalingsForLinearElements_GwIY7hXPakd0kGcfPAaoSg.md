#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Quadrature](BoSSS_Foundation_Quadrature.md 'BoSSS.Foundation.Quadrature').[Quadrature&lt;TQuadRule,TDomain&gt;](Quadrature_TQuadRule_TDomain_.md 'BoSSS.Foundation.Quadrature.Quadrature&lt;TQuadRule,TDomain&gt;')
## Quadrature&lt;TQuadRule,TDomain&gt;.GetScalingsForLinearElements(int, int) Method
Implement this method by returning the correct scaling factors for  
elements with a linear mapping of the domain of integration (e.g., cell volumes).  
```csharp
protected abstract ilPSP.MultidimensionalArray GetScalingsForLinearElements(int i0, int L);
```
#### Parameters
<a name='BoSSS_Foundation_Quadrature_Quadrature_TQuadRule_TDomain__GetScalingsForLinearElements(int_int)_i0'></a>
`i0` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
<a name='BoSSS_Foundation_Quadrature_Quadrature_TQuadRule_TDomain__GetScalingsForLinearElements(int_int)_L'></a>
`L` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
#### Returns
[ilPSP.MultidimensionalArray](https://docs.microsoft.com/en-us/dotnet/api/ilPSP.MultidimensionalArray 'ilPSP.MultidimensionalArray')  
A list of scaling factors  
