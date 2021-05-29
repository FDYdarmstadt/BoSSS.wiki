#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation](BoSSS_Foundation.md 'BoSSS.Foundation').[DGField](DGField.md 'BoSSS.Foundation.DGField')
## DGField.LocalLxError(ScalarFunction, Func&lt;double[],double,double,double&gt;, ICompositeQuadRule&lt;QuadRule&gt;) Method
Variant of  
[LxError(ScalarFunction, Func<double, double, double>, ICompositeQuadRule<QuadRule>)](https://docs.microsoft.com/en-us/dotnet/api/LxError#LxError_ScalarFunction, Func<double, double, double>, ICompositeQuadRule<QuadRule>_ 'LxError(ScalarFunction, Func<double, double, double>, ICompositeQuadRule<QuadRule>)')  
that computes the cell-local Lx norm (and does thus not include MPI  
communication)  
```csharp
public double[] LocalLxError(BoSSS.Foundation.ScalarFunction function, System.Func<double[],double,double,double> Map, BoSSS.Foundation.Quadrature.ICompositeQuadRule<BoSSS.Foundation.Quadrature.QuadRule> quadRule);
```
#### Parameters
<a name='BoSSS_Foundation_DGField_LocalLxError(BoSSS_Foundation_ScalarFunction_System_Func_double___double_double_double__BoSSS_Foundation_Quadrature_ICompositeQuadRule_BoSSS_Foundation_Quadrature_QuadRule_)_function'></a>
`function` [ScalarFunction(MultidimensionalArray, MultidimensionalArray)](BoSSS_Foundation_ScalarFunction_CwYbcmsqIZaDWWsfdOXQsg.md 'BoSSS.Foundation.ScalarFunction(ilPSP.MultidimensionalArray, ilPSP.MultidimensionalArray)')  
Optional: Reference function for error computation. If null, zero  
is taken as the reference function  
  
<a name='BoSSS_Foundation_DGField_LocalLxError(BoSSS_Foundation_ScalarFunction_System_Func_double___double_double_double__BoSSS_Foundation_Quadrature_ICompositeQuadRule_BoSSS_Foundation_Quadrature_QuadRule_)_Map'></a>
`Map` [System.Func&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Func-4 'System.Func`4')[System.Double](https://docs.microsoft.com/en-us/dotnet/api/System.Double 'System.Double')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Func-4 'System.Func`4')[System.Double](https://docs.microsoft.com/en-us/dotnet/api/System.Double 'System.Double')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Func-4 'System.Func`4')[System.Double](https://docs.microsoft.com/en-us/dotnet/api/System.Double 'System.Double')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Func-4 'System.Func`4')[System.Double](https://docs.microsoft.com/en-us/dotnet/api/System.Double 'System.Double')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Func-4 'System.Func`4')  
Arbitrary mapping applied to the values of this field and  
[function](DGField_LocalLxError_alPu7UKxqAZrxpwcchXRAQ.md#BoSSS_Foundation_DGField_LocalLxError(BoSSS_Foundation_ScalarFunction_System_Func_double___double_double_double__BoSSS_Foundation_Quadrature_ICompositeQuadRule_BoSSS_Foundation_Quadrature_QuadRule_)_function 'BoSSS.Foundation.DGField.LocalLxError(BoSSS.Foundation.ScalarFunction, System.Func&lt;double[],double,double,double&gt;, BoSSS.Foundation.Quadrature.ICompositeQuadRule&lt;BoSSS.Foundation.Quadrature.QuadRule&gt;).function') at some point, which is finally  
integrated. E.g., the mapping for an L2-error would be  
\f$ (a,b) => (a - b)^2 \f$, where \f$ a \f$ is the value of this  
field at some point \f$ \vec{x} \f$ and \f$ b \f$ is the value of  
[function](DGField_LocalLxError_alPu7UKxqAZrxpwcchXRAQ.md#BoSSS_Foundation_DGField_LocalLxError(BoSSS_Foundation_ScalarFunction_System_Func_double___double_double_double__BoSSS_Foundation_Quadrature_ICompositeQuadRule_BoSSS_Foundation_Quadrature_QuadRule_)_function 'BoSSS.Foundation.DGField.LocalLxError(BoSSS.Foundation.ScalarFunction, System.Func&lt;double[],double,double,double&gt;, BoSSS.Foundation.Quadrature.ICompositeQuadRule&lt;BoSSS.Foundation.Quadrature.QuadRule&gt;).function') at \f$ \vec{x} \f$.  
  
<a name='BoSSS_Foundation_DGField_LocalLxError(BoSSS_Foundation_ScalarFunction_System_Func_double___double_double_double__BoSSS_Foundation_Quadrature_ICompositeQuadRule_BoSSS_Foundation_Quadrature_QuadRule_)_quadRule'></a>
`quadRule` [BoSSS.Foundation.Quadrature.ICompositeQuadRule&lt;](ICompositeQuadRule_TQuadRule_.md 'BoSSS.Foundation.Quadrature.ICompositeQuadRule&lt;TQuadRule&gt;')[QuadRule](QuadRule.md 'BoSSS.Foundation.Quadrature.QuadRule')[&gt;](ICompositeQuadRule_TQuadRule_.md 'BoSSS.Foundation.Quadrature.ICompositeQuadRule&lt;TQuadRule&gt;')  
composite quadrature rule.  
  
#### Returns
[System.Double](https://docs.microsoft.com/en-us/dotnet/api/System.Double 'System.Double')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
The cell-local Lx norm of this field minus  
[function](DGField_LocalLxError_alPu7UKxqAZrxpwcchXRAQ.md#BoSSS_Foundation_DGField_LocalLxError(BoSSS_Foundation_ScalarFunction_System_Func_double___double_double_double__BoSSS_Foundation_Quadrature_ICompositeQuadRule_BoSSS_Foundation_Quadrature_QuadRule_)_function 'BoSSS.Foundation.DGField.LocalLxError(BoSSS.Foundation.ScalarFunction, System.Func&lt;double[],double,double,double&gt;, BoSSS.Foundation.Quadrature.ICompositeQuadRule&lt;BoSSS.Foundation.Quadrature.QuadRule&gt;).function'), approximated by the quadrature rule  
[quadRule](DGField_LocalLxError_alPu7UKxqAZrxpwcchXRAQ.md#BoSSS_Foundation_DGField_LocalLxError(BoSSS_Foundation_ScalarFunction_System_Func_double___double_double_double__BoSSS_Foundation_Quadrature_ICompositeQuadRule_BoSSS_Foundation_Quadrature_QuadRule_)_quadRule 'BoSSS.Foundation.DGField.LocalLxError(BoSSS.Foundation.ScalarFunction, System.Func&lt;double[],double,double,double&gt;, BoSSS.Foundation.Quadrature.ICompositeQuadRule&lt;BoSSS.Foundation.Quadrature.QuadRule&gt;).quadRule')
