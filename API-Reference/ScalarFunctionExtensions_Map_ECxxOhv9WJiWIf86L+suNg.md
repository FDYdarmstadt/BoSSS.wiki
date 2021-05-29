#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation](BoSSS_Foundation.md 'BoSSS.Foundation').[ScalarFunctionExtensions](ScalarFunctionExtensions.md 'BoSSS.Foundation.ScalarFunctionExtensions')
## ScalarFunctionExtensions.Map(ScalarFunctionEx, Func&lt;double,double&gt;) Method
creates a [ScalarFunctionEx(int, int, NodeSet, MultidimensionalArray)](BoSSS_Foundation_ScalarFunctionEx_ZcBcEQndKBzyXQ2tAdzlvA.md 'BoSSS.Foundation.ScalarFunctionEx(int, int, BoSSS.Foundation.NodeSet, ilPSP.MultidimensionalArray)') which represents the comosition  
\f$ T \circ f\f$   
```csharp
public static BoSSS.Foundation.ScalarFunctionEx Map(this BoSSS.Foundation.ScalarFunctionEx f, System.Func<double,double> T);
```
#### Parameters
<a name='BoSSS_Foundation_ScalarFunctionExtensions_Map(BoSSS_Foundation_ScalarFunctionEx_System_Func_double_double_)_f'></a>
`f` [ScalarFunctionEx(int, int, NodeSet, MultidimensionalArray)](BoSSS_Foundation_ScalarFunctionEx_ZcBcEQndKBzyXQ2tAdzlvA.md 'BoSSS.Foundation.ScalarFunctionEx(int, int, BoSSS.Foundation.NodeSet, ilPSP.MultidimensionalArray)')  
original function \f$ f\f$ 
  
<a name='BoSSS_Foundation_ScalarFunctionExtensions_Map(BoSSS_Foundation_ScalarFunctionEx_System_Func_double_double_)_T'></a>
`T` [System.Func&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')[System.Double](https://docs.microsoft.com/en-us/dotnet/api/System.Double 'System.Double')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')[System.Double](https://docs.microsoft.com/en-us/dotnet/api/System.Double 'System.Double')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')  
transformation \f$ T\f$ 
  
#### Returns
[ScalarFunctionEx(int, int, NodeSet, MultidimensionalArray)](BoSSS_Foundation_ScalarFunctionEx_ZcBcEQndKBzyXQ2tAdzlvA.md 'BoSSS.Foundation.ScalarFunctionEx(int, int, BoSSS.Foundation.NodeSet, ilPSP.MultidimensionalArray)')  
