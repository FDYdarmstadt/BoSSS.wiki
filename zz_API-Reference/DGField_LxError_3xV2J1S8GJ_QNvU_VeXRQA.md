#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation](BoSSS_Foundation.md 'BoSSS.Foundation').[DGField](DGField.md 'BoSSS.Foundation.DGField')
## DGField.LxError(ScalarFunction, Func&lt;double[],double,double,double&gt;, ICompositeQuadRule&lt;QuadRule&gt;, int) Method
This call computes an integral measure which may depend on   
this [DGField](DGField.md 'BoSSS.Foundation.DGField') an the given [function](DGField_LxError_3xV2J1S8GJ_QNvU_VeXRQA.md#BoSSS_Foundation_DGField_LxError(BoSSS_Foundation_ScalarFunction_System_Func_double___double_double_double__BoSSS_Foundation_Quadrature_ICompositeQuadRule_BoSSS_Foundation_Quadrature_QuadRule__int)_function 'BoSSS.Foundation.DGField.LxError(BoSSS.Foundation.ScalarFunction, System.Func&lt;double[],double,double,double&gt;, BoSSS.Foundation.Quadrature.ICompositeQuadRule&lt;BoSSS.Foundation.Quadrature.QuadRule&gt;, int).function');  
This is a collective call, it must be invoked by all   
MPI processes within the communicator; internally, it invokes MPI_Allreduce;  
```csharp
public double LxError(BoSSS.Foundation.ScalarFunction function, System.Func<double[],double,double,double> Map, BoSSS.Foundation.Quadrature.ICompositeQuadRule<BoSSS.Foundation.Quadrature.QuadRule> rule, int Quadrature_ChunkDataLimitOverride=0);
```
#### Parameters
<a name='BoSSS_Foundation_DGField_LxError(BoSSS_Foundation_ScalarFunction_System_Func_double___double_double_double__BoSSS_Foundation_Quadrature_ICompositeQuadRule_BoSSS_Foundation_Quadrature_QuadRule__int)_function'></a>
`function` [ScalarFunction(MultidimensionalArray, MultidimensionalArray)](BoSSS_Foundation_ScalarFunction_CwYbcmsqIZaDWWsfdOXQsg.md 'BoSSS.Foundation.ScalarFunction(ilPSP.MultidimensionalArray, ilPSP.MultidimensionalArray)')  
Optional: Reference function for error computation. If null, zero  
is taken as the reference function  
  
<a name='BoSSS_Foundation_DGField_LxError(BoSSS_Foundation_ScalarFunction_System_Func_double___double_double_double__BoSSS_Foundation_Quadrature_ICompositeQuadRule_BoSSS_Foundation_Quadrature_QuadRule__int)_Map'></a>
`Map` [System.Func&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Func-4 'System.Func`4')[System.Double](https://docs.microsoft.com/en-us/dotnet/api/System.Double 'System.Double')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Func-4 'System.Func`4')[System.Double](https://docs.microsoft.com/en-us/dotnet/api/System.Double 'System.Double')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Func-4 'System.Func`4')[System.Double](https://docs.microsoft.com/en-us/dotnet/api/System.Double 'System.Double')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Func-4 'System.Func`4')[System.Double](https://docs.microsoft.com/en-us/dotnet/api/System.Double 'System.Double')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Func-4 'System.Func`4')  
Arbitrary mapping applied to the values of this field and  
[function](DGField_LxError_3xV2J1S8GJ_QNvU_VeXRQA.md#BoSSS_Foundation_DGField_LxError(BoSSS_Foundation_ScalarFunction_System_Func_double___double_double_double__BoSSS_Foundation_Quadrature_ICompositeQuadRule_BoSSS_Foundation_Quadrature_QuadRule__int)_function 'BoSSS.Foundation.DGField.LxError(BoSSS.Foundation.ScalarFunction, System.Func&lt;double[],double,double,double&gt;, BoSSS.Foundation.Quadrature.ICompositeQuadRule&lt;BoSSS.Foundation.Quadrature.QuadRule&gt;, int).function') at some point, which is finally integrated.  
E.g., the mapping for an L2-error would be \f$ (\vec{x},a,b) => (a - b)^2 \f$,   
where \f$ a \f$ is the value of this field at some point \f$ \vec{x} \f$ and  
\f$ b \f$ is the value of [function](DGField_LxError_3xV2J1S8GJ_QNvU_VeXRQA.md#BoSSS_Foundation_DGField_LxError(BoSSS_Foundation_ScalarFunction_System_Func_double___double_double_double__BoSSS_Foundation_Quadrature_ICompositeQuadRule_BoSSS_Foundation_Quadrature_QuadRule__int)_function 'BoSSS.Foundation.DGField.LxError(BoSSS.Foundation.ScalarFunction, System.Func&lt;double[],double,double,double&gt;, BoSSS.Foundation.Quadrature.ICompositeQuadRule&lt;BoSSS.Foundation.Quadrature.QuadRule&gt;, int).function') at \f$ \vec{x} \f$.  
  
<a name='BoSSS_Foundation_DGField_LxError(BoSSS_Foundation_ScalarFunction_System_Func_double___double_double_double__BoSSS_Foundation_Quadrature_ICompositeQuadRule_BoSSS_Foundation_Quadrature_QuadRule__int)_rule'></a>
`rule` [BoSSS.Foundation.Quadrature.ICompositeQuadRule&lt;](ICompositeQuadRule_TQuadRule_.md 'BoSSS.Foundation.Quadrature.ICompositeQuadRule&lt;TQuadRule&gt;')[QuadRule](QuadRule.md 'BoSSS.Foundation.Quadrature.QuadRule')[&gt;](ICompositeQuadRule_TQuadRule_.md 'BoSSS.Foundation.Quadrature.ICompositeQuadRule&lt;TQuadRule&gt;')  
composite quadrature rule.  
  
<a name='BoSSS_Foundation_DGField_LxError(BoSSS_Foundation_ScalarFunction_System_Func_double___double_double_double__BoSSS_Foundation_Quadrature_ICompositeQuadRule_BoSSS_Foundation_Quadrature_QuadRule__int)_Quadrature_ChunkDataLimitOverride'></a>
`Quadrature_ChunkDataLimitOverride` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
see [ChunkDataLimitOverride](Quadrature_TQuadRule_TDomain__ChunkDataLimitOverride.md 'BoSSS.Foundation.Quadrature.Quadrature&lt;TQuadRule,TDomain&gt;.ChunkDataLimitOverride')
  
#### Returns
[System.Double](https://docs.microsoft.com/en-us/dotnet/api/System.Double 'System.Double')  
on all invoking MPI processes, the L2 norm of  
this field minus [function](DGField_LxError_3xV2J1S8GJ_QNvU_VeXRQA.md#BoSSS_Foundation_DGField_LxError(BoSSS_Foundation_ScalarFunction_System_Func_double___double_double_double__BoSSS_Foundation_Quadrature_ICompositeQuadRule_BoSSS_Foundation_Quadrature_QuadRule__int)_function 'BoSSS.Foundation.DGField.LxError(BoSSS.Foundation.ScalarFunction, System.Func&lt;double[],double,double,double&gt;, BoSSS.Foundation.Quadrature.ICompositeQuadRule&lt;BoSSS.Foundation.Quadrature.QuadRule&gt;, int).function'), approximated by the  
quadrature rule [rule](DGField_LxError_3xV2J1S8GJ_QNvU_VeXRQA.md#BoSSS_Foundation_DGField_LxError(BoSSS_Foundation_ScalarFunction_System_Func_double___double_double_double__BoSSS_Foundation_Quadrature_ICompositeQuadRule_BoSSS_Foundation_Quadrature_QuadRule__int)_rule 'BoSSS.Foundation.DGField.LxError(BoSSS.Foundation.ScalarFunction, System.Func&lt;double[],double,double,double&gt;, BoSSS.Foundation.Quadrature.ICompositeQuadRule&lt;BoSSS.Foundation.Quadrature.QuadRule&gt;, int).rule')
