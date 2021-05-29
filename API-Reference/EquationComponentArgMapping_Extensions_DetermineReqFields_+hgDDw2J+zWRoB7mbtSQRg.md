#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Quadrature.FluxQuadCommon](BoSSS_Foundation_Quadrature_FluxQuadCommon.md 'BoSSS.Foundation.Quadrature.FluxQuadCommon').[EquationComponentArgMapping_Extensions](EquationComponentArgMapping_Extensions.md 'BoSSS.Foundation.Quadrature.FluxQuadCommon.EquationComponentArgMapping_Extensions')
## EquationComponentArgMapping_Extensions.DetermineReqFields&lt;T&gt;(EquationComponentArgMapping&lt;T&gt;[], bool[], Func&lt;T,bool&gt;) Method
Utility function to determine whether it is required to evaluate some DG field resp its gradient.  
```csharp
public static void DetermineReqFields<T>(this BoSSS.Foundation.Quadrature.FluxQuadCommon.EquationComponentArgMapping<T>[] ecm, bool[] ValueRequired, System.Func<T,bool> det)
    where T : BoSSS.Foundation.IEquationComponent;
```
#### Type parameters
<a name='BoSSS_Foundation_Quadrature_FluxQuadCommon_EquationComponentArgMapping_Extensions_DetermineReqFields_T_(BoSSS_Foundation_Quadrature_FluxQuadCommon_EquationComponentArgMapping_T____bool___System_Func_T_bool_)_T'></a>
`T`  
  
#### Parameters
<a name='BoSSS_Foundation_Quadrature_FluxQuadCommon_EquationComponentArgMapping_Extensions_DetermineReqFields_T_(BoSSS_Foundation_Quadrature_FluxQuadCommon_EquationComponentArgMapping_T____bool___System_Func_T_bool_)_ecm'></a>
`ecm` [BoSSS.Foundation.Quadrature.FluxQuadCommon.EquationComponentArgMapping&lt;](EquationComponentArgMapping_T_.md 'BoSSS.Foundation.Quadrature.FluxQuadCommon.EquationComponentArgMapping&lt;T&gt;')[T](EquationComponentArgMapping_Extensions_DetermineReqFields_+hgDDw2J+zWRoB7mbtSQRg.md#BoSSS_Foundation_Quadrature_FluxQuadCommon_EquationComponentArgMapping_Extensions_DetermineReqFields_T_(BoSSS_Foundation_Quadrature_FluxQuadCommon_EquationComponentArgMapping_T____bool___System_Func_T_bool_)_T 'BoSSS.Foundation.Quadrature.FluxQuadCommon.EquationComponentArgMapping_Extensions.DetermineReqFields&lt;T&gt;(BoSSS.Foundation.Quadrature.FluxQuadCommon.EquationComponentArgMapping&lt;T&gt;[], bool[], System.Func&lt;T,bool&gt;).T')[&gt;](EquationComponentArgMapping_T_.md 'BoSSS.Foundation.Quadrature.FluxQuadCommon.EquationComponentArgMapping&lt;T&gt;')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
  
<a name='BoSSS_Foundation_Quadrature_FluxQuadCommon_EquationComponentArgMapping_Extensions_DetermineReqFields_T_(BoSSS_Foundation_Quadrature_FluxQuadCommon_EquationComponentArgMapping_T____bool___System_Func_T_bool_)_ValueRequired'></a>
`ValueRequired` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
  
<a name='BoSSS_Foundation_Quadrature_FluxQuadCommon_EquationComponentArgMapping_Extensions_DetermineReqFields_T_(BoSSS_Foundation_Quadrature_FluxQuadCommon_EquationComponentArgMapping_T____bool___System_Func_T_bool_)_det'></a>
`det` [System.Func&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')[T](EquationComponentArgMapping_Extensions_DetermineReqFields_+hgDDw2J+zWRoB7mbtSQRg.md#BoSSS_Foundation_Quadrature_FluxQuadCommon_EquationComponentArgMapping_Extensions_DetermineReqFields_T_(BoSSS_Foundation_Quadrature_FluxQuadCommon_EquationComponentArgMapping_T____bool___System_Func_T_bool_)_T 'BoSSS.Foundation.Quadrature.FluxQuadCommon.EquationComponentArgMapping_Extensions.DetermineReqFields&lt;T&gt;(BoSSS.Foundation.Quadrature.FluxQuadCommon.EquationComponentArgMapping&lt;T&gt;[], bool[], System.Func&lt;T,bool&gt;).T')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')  
  
