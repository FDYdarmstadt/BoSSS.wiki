#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation](BoSSS_Foundation.md 'BoSSS.Foundation').[QuadOrderFunc](QuadOrderFunc.md 'BoSSS.Foundation.QuadOrderFunc')
## QuadOrderFunc.NonLinear(int) Method
Assumes a non-linear integrand where the highest term behaves like  
\f$  u^{\texttt{NonLinDeg"}} \f$  
```csharp
public static System.Func<int[],int[],int[],int> NonLinear(int NonLinDeg);
```
#### Parameters
<a name='BoSSS_Foundation_QuadOrderFunc_NonLinear(int)_NonLinDeg'></a>
`NonLinDeg` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
#### Returns
[System.Func&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Func-4 'System.Func`4')[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Func-4 'System.Func`4')[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Func-4 'System.Func`4')[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Func-4 'System.Func`4')[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Func-4 'System.Func`4')  
A function that computes an integration degree according to  
[NonLinDeg](QuadOrderFunc_NonLinear_HP0MFHdd1YRoETBcNzbk3A.md#BoSSS_Foundation_QuadOrderFunc_NonLinear(int)_NonLinDeg 'BoSSS.Foundation.QuadOrderFunc.NonLinear(int).NonLinDeg') + $codomainDegree + $parameterDegree  
and rounding the result to the next highest even number  
