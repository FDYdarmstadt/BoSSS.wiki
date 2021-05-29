#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Quadrature.FluxQuadCommon](BoSSS_Foundation_Quadrature_FluxQuadCommon.md 'BoSSS.Foundation.Quadrature.FluxQuadCommon').[EquationComponentArgMapping&lt;T&gt;](EquationComponentArgMapping_T_.md 'BoSSS.Foundation.Quadrature.FluxQuadCommon.EquationComponentArgMapping&lt;T&gt;')
## EquationComponentArgMapping&lt;T&gt;.MapArguments(MultidimensionalArray[], T, bool) Method
reorders the values of the domain variables ([FieldValues](EquationComponentArgMapping_T__MapArguments_2yRtK5i45Ys8q6vcE3O7qQ.md#BoSSS_Foundation_Quadrature_FluxQuadCommon_EquationComponentArgMapping_T__MapArguments(ilPSP_MultidimensionalArray___T_bool)_FieldValues 'BoSSS.Foundation.Quadrature.FluxQuadCommon.EquationComponentArgMapping&lt;T&gt;.MapArguments(ilPSP.MultidimensionalArray[], T, bool).FieldValues'))  
to comply with the argument and paramter ordering of component [comp](EquationComponentArgMapping_T__MapArguments_2yRtK5i45Ys8q6vcE3O7qQ.md#BoSSS_Foundation_Quadrature_FluxQuadCommon_EquationComponentArgMapping_T__MapArguments(ilPSP_MultidimensionalArray___T_bool)_comp 'BoSSS.Foundation.Quadrature.FluxQuadCommon.EquationComponentArgMapping&lt;T&gt;.MapArguments(ilPSP.MultidimensionalArray[], T, bool).comp').  
```csharp
public ilPSP.MultidimensionalArray[] MapArguments(ilPSP.MultidimensionalArray[] FieldValues, T comp, bool OnlyArgs=false);
```
#### Parameters
<a name='BoSSS_Foundation_Quadrature_FluxQuadCommon_EquationComponentArgMapping_T__MapArguments(ilPSP_MultidimensionalArray___T_bool)_FieldValues'></a>
`FieldValues` [ilPSP.MultidimensionalArray](https://docs.microsoft.com/en-us/dotnet/api/ilPSP.MultidimensionalArray 'ilPSP.MultidimensionalArray')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
  
<a name='BoSSS_Foundation_Quadrature_FluxQuadCommon_EquationComponentArgMapping_T__MapArguments(ilPSP_MultidimensionalArray___T_bool)_comp'></a>
`comp` [T](EquationComponentArgMapping_T_.md#BoSSS_Foundation_Quadrature_FluxQuadCommon_EquationComponentArgMapping_T__T 'BoSSS.Foundation.Quadrature.FluxQuadCommon.EquationComponentArgMapping&lt;T&gt;.T')  
  
<a name='BoSSS_Foundation_Quadrature_FluxQuadCommon_EquationComponentArgMapping_T__MapArguments(ilPSP_MultidimensionalArray___T_bool)_OnlyArgs'></a>
`OnlyArgs` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
  
#### Returns
[ilPSP.MultidimensionalArray](https://docs.microsoft.com/en-us/dotnet/api/ilPSP.MultidimensionalArray 'ilPSP.MultidimensionalArray')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
