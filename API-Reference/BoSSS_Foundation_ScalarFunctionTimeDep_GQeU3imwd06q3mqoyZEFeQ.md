#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation](BoSSS_Foundation.md 'BoSSS.Foundation')
## ScalarFunctionTimeDep(MultidimensionalArray, double, MultidimensionalArray) Delegate
delegate for time-dependent scalar functions in D-dimensional space,  
vectorized definition.  
```csharp
public delegate void ScalarFunctionTimeDep(ilPSP.MultidimensionalArray input, double time, ilPSP.MultidimensionalArray output);
```
#### Parameters
<a name='BoSSS_Foundation_ScalarFunctionTimeDep(ilPSP_MultidimensionalArray_double_ilPSP_MultidimensionalArray)_input'></a>
`input` [ilPSP.MultidimensionalArray](https://docs.microsoft.com/en-us/dotnet/api/ilPSP.MultidimensionalArray 'ilPSP.MultidimensionalArray')  
positions in space at which the function should be evaluated;  
            1st index: point index;  
            2nd index: spatial coordinate vector (from 0 to D-1);  
            
  
<a name='BoSSS_Foundation_ScalarFunctionTimeDep(ilPSP_MultidimensionalArray_double_ilPSP_MultidimensionalArray)_time'></a>
`time` [System.Double](https://docs.microsoft.com/en-us/dotnet/api/System.Double 'System.Double')  
time  
  
<a name='BoSSS_Foundation_ScalarFunctionTimeDep(ilPSP_MultidimensionalArray_double_ilPSP_MultidimensionalArray)_output'></a>
`output` [ilPSP.MultidimensionalArray](https://docs.microsoft.com/en-us/dotnet/api/ilPSP.MultidimensionalArray 'ilPSP.MultidimensionalArray')  
result of function evaluation;  
            1st index: point index, corresponds with 1st index of [input](BoSSS_Foundation_ScalarFunctionTimeDep_GQeU3imwd06q3mqoyZEFeQ.md#BoSSS_Foundation_ScalarFunctionTimeDep(ilPSP_MultidimensionalArray_double_ilPSP_MultidimensionalArray)_input 'BoSSS.Foundation.ScalarFunctionTimeDep(ilPSP.MultidimensionalArray, double, ilPSP.MultidimensionalArray).input')
  
