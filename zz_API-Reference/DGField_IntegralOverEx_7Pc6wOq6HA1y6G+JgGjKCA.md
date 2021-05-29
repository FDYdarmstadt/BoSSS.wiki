#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation](BoSSS_Foundation.md 'BoSSS.Foundation').[DGField](DGField.md 'BoSSS.Foundation.DGField')
## DGField.IntegralOverEx(CellQuadratureScheme, Func&lt;Vector,double[],int,double&gt;, int, DGField[]) Method
integrates some arbitrary function [f](DGField_IntegralOverEx_7Pc6wOq6HA1y6G+JgGjKCA.md#BoSSS_Foundation_DGField_IntegralOverEx(BoSSS_Foundation_Quadrature_CellQuadratureScheme_System_Func_ilPSP_Vector_double___int_double__int_BoSSS_Foundation_DGField__)_f 'BoSSS.Foundation.DGField.IntegralOverEx(BoSSS.Foundation.Quadrature.CellQuadratureScheme, System.Func&lt;ilPSP.Vector,double[],int,double&gt;, int, BoSSS.Foundation.DGField[]).f') (which  
depends on DG fields [Fields](DGField_IntegralOverEx_7Pc6wOq6HA1y6G+JgGjKCA.md#BoSSS_Foundation_DGField_IntegralOverEx(BoSSS_Foundation_Quadrature_CellQuadratureScheme_System_Func_ilPSP_Vector_double___int_double__int_BoSSS_Foundation_DGField__)_Fields 'BoSSS.Foundation.DGField.IntegralOverEx(BoSSS.Foundation.Quadrature.CellQuadratureScheme, System.Func&lt;ilPSP.Vector,double[],int,double&gt;, int, BoSSS.Foundation.DGField[]).Fields')) over some domain  
implied by [scheme](DGField_IntegralOverEx_7Pc6wOq6HA1y6G+JgGjKCA.md#BoSSS_Foundation_DGField_IntegralOverEx(BoSSS_Foundation_Quadrature_CellQuadratureScheme_System_Func_ilPSP_Vector_double___int_double__int_BoSSS_Foundation_DGField__)_scheme 'BoSSS.Foundation.DGField.IntegralOverEx(BoSSS.Foundation.Quadrature.CellQuadratureScheme, System.Func&lt;ilPSP.Vector,double[],int,double&gt;, int, BoSSS.Foundation.DGField[]).scheme')
```csharp
public static double IntegralOverEx(BoSSS.Foundation.Quadrature.CellQuadratureScheme scheme, System.Func<ilPSP.Vector,double[],int,double> f, int OverIntegrationMultiplier=2, params BoSSS.Foundation.DGField[] Fields);
```
#### Parameters
<a name='BoSSS_Foundation_DGField_IntegralOverEx(BoSSS_Foundation_Quadrature_CellQuadratureScheme_System_Func_ilPSP_Vector_double___int_double__int_BoSSS_Foundation_DGField__)_scheme'></a>
`scheme` [CellQuadratureScheme](CellQuadratureScheme.md 'BoSSS.Foundation.Quadrature.CellQuadratureScheme')  
specification of quadrature rule and integration domain  
  
<a name='BoSSS_Foundation_DGField_IntegralOverEx(BoSSS_Foundation_Quadrature_CellQuadratureScheme_System_Func_ilPSP_Vector_double___int_double__int_BoSSS_Foundation_DGField__)_f'></a>
`f` [System.Func&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Func-4 'System.Func`4')[ilPSP.Vector](https://docs.microsoft.com/en-us/dotnet/api/ilPSP.Vector 'ilPSP.Vector')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Func-4 'System.Func`4')[System.Double](https://docs.microsoft.com/en-us/dotnet/api/System.Double 'System.Double')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Func-4 'System.Func`4')[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Func-4 'System.Func`4')[System.Double](https://docs.microsoft.com/en-us/dotnet/api/System.Double 'System.Double')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Func-4 'System.Func`4')  
integrand  
  
<a name='BoSSS_Foundation_DGField_IntegralOverEx(BoSSS_Foundation_Quadrature_CellQuadratureScheme_System_Func_ilPSP_Vector_double___int_double__int_BoSSS_Foundation_DGField__)_OverIntegrationMultiplier'></a>
`OverIntegrationMultiplier` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
Multiplier for Quadrature Order  
  
<a name='BoSSS_Foundation_DGField_IntegralOverEx(BoSSS_Foundation_Quadrature_CellQuadratureScheme_System_Func_ilPSP_Vector_double___int_double__int_BoSSS_Foundation_DGField__)_Fields'></a>
`Fields` [DGField](DGField.md 'BoSSS.Foundation.DGField')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
input arguments for function [f](DGField_IntegralOverEx_7Pc6wOq6HA1y6G+JgGjKCA.md#BoSSS_Foundation_DGField_IntegralOverEx(BoSSS_Foundation_Quadrature_CellQuadratureScheme_System_Func_ilPSP_Vector_double___int_double__int_BoSSS_Foundation_DGField__)_f 'BoSSS.Foundation.DGField.IntegralOverEx(BoSSS.Foundation.Quadrature.CellQuadratureScheme, System.Func&lt;ilPSP.Vector,double[],int,double&gt;, int, BoSSS.Foundation.DGField[]).f')
  
#### Returns
[System.Double](https://docs.microsoft.com/en-us/dotnet/api/System.Double 'System.Double')  
the integral of [f](DGField_IntegralOverEx_7Pc6wOq6HA1y6G+JgGjKCA.md#BoSSS_Foundation_DGField_IntegralOverEx(BoSSS_Foundation_Quadrature_CellQuadratureScheme_System_Func_ilPSP_Vector_double___int_double__int_BoSSS_Foundation_DGField__)_f 'BoSSS.Foundation.DGField.IntegralOverEx(BoSSS.Foundation.Quadrature.CellQuadratureScheme, System.Func&lt;ilPSP.Vector,double[],int,double&gt;, int, BoSSS.Foundation.DGField[]).f') over the domain implied by  
[scheme](DGField_IntegralOverEx_7Pc6wOq6HA1y6G+JgGjKCA.md#BoSSS_Foundation_DGField_IntegralOverEx(BoSSS_Foundation_Quadrature_CellQuadratureScheme_System_Func_ilPSP_Vector_double___int_double__int_BoSSS_Foundation_DGField__)_scheme 'BoSSS.Foundation.DGField.IntegralOverEx(BoSSS.Foundation.Quadrature.CellQuadratureScheme, System.Func&lt;ilPSP.Vector,double[],int,double&gt;, int, BoSSS.Foundation.DGField[]).scheme')
