#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation](BoSSS_Foundation.md 'BoSSS.Foundation').[DGField](DGField.md 'BoSSS.Foundation.DGField')
## DGField.LxError(ScalarFunctionEx, Func&lt;double[],double,double,double&gt;, ICompositeQuadRule&lt;QuadRule&gt;) Method
This call computes an integral measure which may depend on   
this [DGField](DGField.md 'BoSSS.Foundation.DGField') an the given [function](DGField_LxError_pPMnsQ9x4BWIQmkaGP1Esw.md#BoSSS_Foundation_DGField_LxError(BoSSS_Foundation_ScalarFunctionEx_System_Func_double___double_double_double__BoSSS_Foundation_Quadrature_ICompositeQuadRule_BoSSS_Foundation_Quadrature_QuadRule_)_function 'BoSSS.Foundation.DGField.LxError(BoSSS.Foundation.ScalarFunctionEx, System.Func&lt;double[],double,double,double&gt;, BoSSS.Foundation.Quadrature.ICompositeQuadRule&lt;BoSSS.Foundation.Quadrature.QuadRule&gt;).function');  
This is a collective call, it must be invoked by all   
MPI processes within the communicator; internally, it invokes MPI_Allreduce;  
```csharp
public double LxError(BoSSS.Foundation.ScalarFunctionEx function, System.Func<double[],double,double,double> Map, BoSSS.Foundation.Quadrature.ICompositeQuadRule<BoSSS.Foundation.Quadrature.QuadRule> rule);
```
#### Parameters
<a name='BoSSS_Foundation_DGField_LxError(BoSSS_Foundation_ScalarFunctionEx_System_Func_double___double_double_double__BoSSS_Foundation_Quadrature_ICompositeQuadRule_BoSSS_Foundation_Quadrature_QuadRule_)_function'></a>
`function` [ScalarFunctionEx(int, int, NodeSet, MultidimensionalArray)](BoSSS_Foundation_ScalarFunctionEx_ZcBcEQndKBzyXQ2tAdzlvA.md 'BoSSS.Foundation.ScalarFunctionEx(int, int, BoSSS.Foundation.NodeSet, ilPSP.MultidimensionalArray)')  
  
<a name='BoSSS_Foundation_DGField_LxError(BoSSS_Foundation_ScalarFunctionEx_System_Func_double___double_double_double__BoSSS_Foundation_Quadrature_ICompositeQuadRule_BoSSS_Foundation_Quadrature_QuadRule_)_Map'></a>
`Map` [System.Func&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Func-4 'System.Func`4')[System.Double](https://docs.microsoft.com/en-us/dotnet/api/System.Double 'System.Double')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Func-4 'System.Func`4')[System.Double](https://docs.microsoft.com/en-us/dotnet/api/System.Double 'System.Double')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Func-4 'System.Func`4')[System.Double](https://docs.microsoft.com/en-us/dotnet/api/System.Double 'System.Double')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Func-4 'System.Func`4')[System.Double](https://docs.microsoft.com/en-us/dotnet/api/System.Double 'System.Double')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Func-4 'System.Func`4')  
Arbiter mapping applied to the values of this field and  
[function](DGField_LxError_pPMnsQ9x4BWIQmkaGP1Esw.md#BoSSS_Foundation_DGField_LxError(BoSSS_Foundation_ScalarFunctionEx_System_Func_double___double_double_double__BoSSS_Foundation_Quadrature_ICompositeQuadRule_BoSSS_Foundation_Quadrature_QuadRule_)_function 'BoSSS.Foundation.DGField.LxError(BoSSS.Foundation.ScalarFunctionEx, System.Func&lt;double[],double,double,double&gt;, BoSSS.Foundation.Quadrature.ICompositeQuadRule&lt;BoSSS.Foundation.Quadrature.QuadRule&gt;).function') at some point, which is finally integrated.  
E.g., the mapping for an L2-error would be \f$ (\vec{x},a,b) => (a - b)^2 \f$,   
where \f$ a \f$ is the value of this field at some point \f$ \vec{x} \f$ and  
\f$ b \f$ is the value of [function](DGField_LxError_pPMnsQ9x4BWIQmkaGP1Esw.md#BoSSS_Foundation_DGField_LxError(BoSSS_Foundation_ScalarFunctionEx_System_Func_double___double_double_double__BoSSS_Foundation_Quadrature_ICompositeQuadRule_BoSSS_Foundation_Quadrature_QuadRule_)_function 'BoSSS.Foundation.DGField.LxError(BoSSS.Foundation.ScalarFunctionEx, System.Func&lt;double[],double,double,double&gt;, BoSSS.Foundation.Quadrature.ICompositeQuadRule&lt;BoSSS.Foundation.Quadrature.QuadRule&gt;).function') at \f$ \vec{x} \f$.  
  
<a name='BoSSS_Foundation_DGField_LxError(BoSSS_Foundation_ScalarFunctionEx_System_Func_double___double_double_double__BoSSS_Foundation_Quadrature_ICompositeQuadRule_BoSSS_Foundation_Quadrature_QuadRule_)_rule'></a>
`rule` [BoSSS.Foundation.Quadrature.ICompositeQuadRule&lt;](ICompositeQuadRule_TQuadRule_.md 'BoSSS.Foundation.Quadrature.ICompositeQuadRule&lt;TQuadRule&gt;')[QuadRule](QuadRule.md 'BoSSS.Foundation.Quadrature.QuadRule')[&gt;](ICompositeQuadRule_TQuadRule_.md 'BoSSS.Foundation.Quadrature.ICompositeQuadRule&lt;TQuadRule&gt;')  
composite quadrature rule.  
  
#### Returns
[System.Double](https://docs.microsoft.com/en-us/dotnet/api/System.Double 'System.Double')  
on all invoking MPI processes, the L2 norm of  
this field minus [function](DGField_LxError_pPMnsQ9x4BWIQmkaGP1Esw.md#BoSSS_Foundation_DGField_LxError(BoSSS_Foundation_ScalarFunctionEx_System_Func_double___double_double_double__BoSSS_Foundation_Quadrature_ICompositeQuadRule_BoSSS_Foundation_Quadrature_QuadRule_)_function 'BoSSS.Foundation.DGField.LxError(BoSSS.Foundation.ScalarFunctionEx, System.Func&lt;double[],double,double,double&gt;, BoSSS.Foundation.Quadrature.ICompositeQuadRule&lt;BoSSS.Foundation.Quadrature.QuadRule&gt;).function')
