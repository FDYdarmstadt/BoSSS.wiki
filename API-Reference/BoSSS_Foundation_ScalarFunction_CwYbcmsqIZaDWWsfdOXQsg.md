#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation](BoSSS_Foundation.md 'BoSSS.Foundation')
## ScalarFunction(MultidimensionalArray, MultidimensionalArray) Delegate
delegate for steady-state scalar functions in D-dimensional space,  
vectorized definition.  
```csharp
public delegate void ScalarFunction(ilPSP.MultidimensionalArray input, ilPSP.MultidimensionalArray output);
```
#### Parameters
<a name='BoSSS_Foundation_ScalarFunction(ilPSP_MultidimensionalArray_ilPSP_MultidimensionalArray)_input'></a>
`input` [ilPSP.MultidimensionalArray](https://docs.microsoft.com/en-us/dotnet/api/ilPSP.MultidimensionalArray 'ilPSP.MultidimensionalArray')  
positions in space at which the function should be evaluated;  
            1st index: point index;  
            2nd index: spatial coordinate vector (from 0 to D-1);  
            
  
<a name='BoSSS_Foundation_ScalarFunction(ilPSP_MultidimensionalArray_ilPSP_MultidimensionalArray)_output'></a>
`output` [ilPSP.MultidimensionalArray](https://docs.microsoft.com/en-us/dotnet/api/ilPSP.MultidimensionalArray 'ilPSP.MultidimensionalArray')  
result of function evaluation;  
            1st index: point index, corresponds with 1st index of [input](BoSSS_Foundation_ScalarFunction_CwYbcmsqIZaDWWsfdOXQsg.md#BoSSS_Foundation_ScalarFunction(ilPSP_MultidimensionalArray_ilPSP_MultidimensionalArray)_input 'BoSSS.Foundation.ScalarFunction(ilPSP.MultidimensionalArray, ilPSP.MultidimensionalArray).input')
  
