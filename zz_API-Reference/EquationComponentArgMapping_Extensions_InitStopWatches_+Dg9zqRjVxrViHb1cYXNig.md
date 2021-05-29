#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Quadrature.FluxQuadCommon](BoSSS_Foundation_Quadrature_FluxQuadCommon.md 'BoSSS.Foundation.Quadrature.FluxQuadCommon').[EquationComponentArgMapping_Extensions](EquationComponentArgMapping_Extensions.md 'BoSSS.Foundation.Quadrature.FluxQuadCommon.EquationComponentArgMapping_Extensions')
## EquationComponentArgMapping_Extensions.InitStopWatches&lt;T&gt;(EquationComponentArgMapping&lt;T&gt;[], int, IQuadrature) Method
Creating performance stopwatches and registering them among [CustomTimers](IQuadrature_CustomTimers.md 'BoSSS.Foundation.Quadrature.IQuadrature.CustomTimers') (and related).  
```csharp
public static System.Diagnostics.Stopwatch[][] InitStopWatches<T>(this BoSSS.Foundation.Quadrature.FluxQuadCommon.EquationComponentArgMapping<T>[] fluxes, int FluxEvalPt, BoSSS.Foundation.Quadrature.IQuadrature quad)
    where T : BoSSS.Foundation.IEquationComponent;
```
#### Type parameters
<a name='BoSSS_Foundation_Quadrature_FluxQuadCommon_EquationComponentArgMapping_Extensions_InitStopWatches_T_(BoSSS_Foundation_Quadrature_FluxQuadCommon_EquationComponentArgMapping_T____int_BoSSS_Foundation_Quadrature_IQuadrature)_T'></a>
`T`  
  
#### Parameters
<a name='BoSSS_Foundation_Quadrature_FluxQuadCommon_EquationComponentArgMapping_Extensions_InitStopWatches_T_(BoSSS_Foundation_Quadrature_FluxQuadCommon_EquationComponentArgMapping_T____int_BoSSS_Foundation_Quadrature_IQuadrature)_fluxes'></a>
`fluxes` [BoSSS.Foundation.Quadrature.FluxQuadCommon.EquationComponentArgMapping&lt;](EquationComponentArgMapping_T_.md 'BoSSS.Foundation.Quadrature.FluxQuadCommon.EquationComponentArgMapping&lt;T&gt;')[T](EquationComponentArgMapping_Extensions_InitStopWatches_+Dg9zqRjVxrViHb1cYXNig.md#BoSSS_Foundation_Quadrature_FluxQuadCommon_EquationComponentArgMapping_Extensions_InitStopWatches_T_(BoSSS_Foundation_Quadrature_FluxQuadCommon_EquationComponentArgMapping_T____int_BoSSS_Foundation_Quadrature_IQuadrature)_T 'BoSSS.Foundation.Quadrature.FluxQuadCommon.EquationComponentArgMapping_Extensions.InitStopWatches&lt;T&gt;(BoSSS.Foundation.Quadrature.FluxQuadCommon.EquationComponentArgMapping&lt;T&gt;[], int, BoSSS.Foundation.Quadrature.IQuadrature).T')[&gt;](EquationComponentArgMapping_T_.md 'BoSSS.Foundation.Quadrature.FluxQuadCommon.EquationComponentArgMapping&lt;T&gt;')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
  
<a name='BoSSS_Foundation_Quadrature_FluxQuadCommon_EquationComponentArgMapping_Extensions_InitStopWatches_T_(BoSSS_Foundation_Quadrature_FluxQuadCommon_EquationComponentArgMapping_T____int_BoSSS_Foundation_Quadrature_IQuadrature)_FluxEvalPt'></a>
`FluxEvalPt` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
<a name='BoSSS_Foundation_Quadrature_FluxQuadCommon_EquationComponentArgMapping_Extensions_InitStopWatches_T_(BoSSS_Foundation_Quadrature_FluxQuadCommon_EquationComponentArgMapping_T____int_BoSSS_Foundation_Quadrature_IQuadrature)_quad'></a>
`quad` [IQuadrature](IQuadrature.md 'BoSSS.Foundation.Quadrature.IQuadrature')  
  
#### Returns
[System.Diagnostics.Stopwatch](https://docs.microsoft.com/en-us/dotnet/api/System.Diagnostics.Stopwatch 'System.Diagnostics.Stopwatch')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
