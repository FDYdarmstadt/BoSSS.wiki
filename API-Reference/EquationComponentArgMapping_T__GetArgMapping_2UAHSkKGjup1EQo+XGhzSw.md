#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Quadrature.FluxQuadCommon](BoSSS_Foundation_Quadrature_FluxQuadCommon.md 'BoSSS.Foundation.Quadrature.FluxQuadCommon').[EquationComponentArgMapping&lt;T&gt;](EquationComponentArgMapping_T_.md 'BoSSS.Foundation.Quadrature.FluxQuadCommon.EquationComponentArgMapping&lt;T&gt;')
## EquationComponentArgMapping&lt;T&gt;.GetArgMapping(ISpatialOperator, bool, Func&lt;T,bool&gt;, Func&lt;IEquationComponent,IEquationComponent&gt;) Method
returns a collection of equation components of a certain type ([T](EquationComponentArgMapping_T_.md#BoSSS_Foundation_Quadrature_FluxQuadCommon_EquationComponentArgMapping_T__T 'BoSSS.Foundation.Quadrature.FluxQuadCommon.EquationComponentArgMapping&lt;T&gt;.T'))  
```csharp
public static BoSSS.Foundation.Quadrature.FluxQuadCommon.EquationComponentArgMapping<T>[] GetArgMapping(BoSSS.Foundation.ISpatialOperator op, bool CatParams=false, System.Func<T,bool> F=null, System.Func<BoSSS.Foundation.IEquationComponent,BoSSS.Foundation.IEquationComponent> vectorizer=null);
```
#### Parameters
<a name='BoSSS_Foundation_Quadrature_FluxQuadCommon_EquationComponentArgMapping_T__GetArgMapping(BoSSS_Foundation_ISpatialOperator_bool_System_Func_T_bool__System_Func_BoSSS_Foundation_IEquationComponent_BoSSS_Foundation_IEquationComponent_)_op'></a>
`op` [ISpatialOperator](ISpatialOperator.md 'BoSSS.Foundation.ISpatialOperator')  
  
<a name='BoSSS_Foundation_Quadrature_FluxQuadCommon_EquationComponentArgMapping_T__GetArgMapping(BoSSS_Foundation_ISpatialOperator_bool_System_Func_T_bool__System_Func_BoSSS_Foundation_IEquationComponent_BoSSS_Foundation_IEquationComponent_)_CatParams'></a>
`CatParams` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
if true, parameter variables (see [ParameterOrdering](IEquationComponent_ParameterOrdering.md 'BoSSS.Foundation.IEquationComponent.ParameterOrdering'))  
are concatenated with domain variable names (see [ArgumentOrdering](IEquationComponent_ArgumentOrdering.md 'BoSSS.Foundation.IEquationComponent.ArgumentOrdering')).  
  
<a name='BoSSS_Foundation_Quadrature_FluxQuadCommon_EquationComponentArgMapping_T__GetArgMapping(BoSSS_Foundation_ISpatialOperator_bool_System_Func_T_bool__System_Func_BoSSS_Foundation_IEquationComponent_BoSSS_Foundation_IEquationComponent_)_F'></a>
`F` [System.Func&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')[T](EquationComponentArgMapping_T_.md#BoSSS_Foundation_Quadrature_FluxQuadCommon_EquationComponentArgMapping_T__T 'BoSSS.Foundation.Quadrature.FluxQuadCommon.EquationComponentArgMapping&lt;T&gt;.T')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')  
optional filter;  
should return true, if the component should be added, false if not;   
  
<a name='BoSSS_Foundation_Quadrature_FluxQuadCommon_EquationComponentArgMapping_T__GetArgMapping(BoSSS_Foundation_ISpatialOperator_bool_System_Func_T_bool__System_Func_BoSSS_Foundation_IEquationComponent_BoSSS_Foundation_IEquationComponent_)_vectorizer'></a>
`vectorizer` [System.Func&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')[IEquationComponent](IEquationComponent.md 'BoSSS.Foundation.IEquationComponent')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')[IEquationComponent](IEquationComponent.md 'BoSSS.Foundation.IEquationComponent')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')  
vectorizer option: translate some equation component to another one  
  
#### Returns
[BoSSS.Foundation.Quadrature.FluxQuadCommon.EquationComponentArgMapping&lt;](EquationComponentArgMapping_T_.md 'BoSSS.Foundation.Quadrature.FluxQuadCommon.EquationComponentArgMapping&lt;T&gt;')[T](EquationComponentArgMapping_T_.md#BoSSS_Foundation_Quadrature_FluxQuadCommon_EquationComponentArgMapping_T__T 'BoSSS.Foundation.Quadrature.FluxQuadCommon.EquationComponentArgMapping&lt;T&gt;.T')[&gt;](EquationComponentArgMapping_T_.md 'BoSSS.Foundation.Quadrature.FluxQuadCommon.EquationComponentArgMapping&lt;T&gt;')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
