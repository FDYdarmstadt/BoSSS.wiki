#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation](BoSSS_Foundation.md 'BoSSS.Foundation').[VolumFormParams](VolumFormParams.md 'BoSSS.Foundation.VolumFormParams')
## VolumFormParams.ParameterVars Field
Values of parameter fields at quadrature nodes<br />  
array index: parameter variable, as specified by the parameter mapping (see [ParameterOrdering](IEquationComponent_ParameterOrdering.md 'BoSSS.Foundation.IEquationComponent.ParameterOrdering')); <br />  
for each multidimensional array:   
 - 1st index: cell   
 - 2nd index: node   
```csharp
public MultidimensionalArray[] ParameterVars;
```
#### Field Value
[ilPSP.MultidimensionalArray](https://docs.microsoft.com/en-us/dotnet/api/ilPSP.MultidimensionalArray 'ilPSP.MultidimensionalArray')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')
