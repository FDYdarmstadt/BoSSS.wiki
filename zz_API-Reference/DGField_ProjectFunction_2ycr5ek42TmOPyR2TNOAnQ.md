#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation](BoSSS_Foundation.md 'BoSSS.Foundation').[DGField](DGField.md 'BoSSS.Foundation.DGField')
## DGField.ProjectFunction(double, Func&lt;Vector,double[],int,double&gt;, CellQuadratureScheme, DGField[]) Method
accumulates  
[alpha](DGField_ProjectFunction_2ycr5ek42TmOPyR2TNOAnQ.md#BoSSS_Foundation_DGField_ProjectFunction(double_System_Func_ilPSP_Vector_double___int_double__BoSSS_Foundation_Quadrature_CellQuadratureScheme_BoSSS_Foundation_DGField__)_alpha 'BoSSS.Foundation.DGField.ProjectFunction(double, System.Func&lt;ilPSP.Vector,double[],int,double&gt;, BoSSS.Foundation.Quadrature.CellQuadratureScheme, BoSSS.Foundation.DGField[]).alpha')*[f](DGField_ProjectFunction_2ycr5ek42TmOPyR2TNOAnQ.md#BoSSS_Foundation_DGField_ProjectFunction(double_System_Func_ilPSP_Vector_double___int_double__BoSSS_Foundation_Quadrature_CellQuadratureScheme_BoSSS_Foundation_DGField__)_f 'BoSSS.Foundation.DGField.ProjectFunction(double, System.Func&lt;ilPSP.Vector,double[],int,double&gt;, BoSSS.Foundation.Quadrature.CellQuadratureScheme, BoSSS.Foundation.DGField[]).f')([U](DGField_ProjectFunction_2ycr5ek42TmOPyR2TNOAnQ.md#BoSSS_Foundation_DGField_ProjectFunction(double_System_Func_ilPSP_Vector_double___int_double__BoSSS_Foundation_Quadrature_CellQuadratureScheme_BoSSS_Foundation_DGField__)_U 'BoSSS.Foundation.DGField.ProjectFunction(double, System.Func&lt;ilPSP.Vector,double[],int,double&gt;, BoSSS.Foundation.Quadrature.CellQuadratureScheme, BoSSS.Foundation.DGField[]).U'))  
to this field;  
```csharp
public virtual void ProjectFunction(double alpha, System.Func<ilPSP.Vector,double[],int,double> f, BoSSS.Foundation.Quadrature.CellQuadratureScheme cqs, params BoSSS.Foundation.DGField[] U);
```
#### Parameters
<a name='BoSSS_Foundation_DGField_ProjectFunction(double_System_Func_ilPSP_Vector_double___int_double__BoSSS_Foundation_Quadrature_CellQuadratureScheme_BoSSS_Foundation_DGField__)_alpha'></a>
`alpha` [System.Double](https://docs.microsoft.com/en-us/dotnet/api/System.Double 'System.Double')  
scaling
  
<a name='BoSSS_Foundation_DGField_ProjectFunction(double_System_Func_ilPSP_Vector_double___int_double__BoSSS_Foundation_Quadrature_CellQuadratureScheme_BoSSS_Foundation_DGField__)_f'></a>
`f` [System.Func&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Func-4 'System.Func`4')[ilPSP.Vector](https://docs.microsoft.com/en-us/dotnet/api/ilPSP.Vector 'ilPSP.Vector')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Func-4 'System.Func`4')[System.Double](https://docs.microsoft.com/en-us/dotnet/api/System.Double 'System.Double')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Func-4 'System.Func`4')[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Func-4 'System.Func`4')[System.Double](https://docs.microsoft.com/en-us/dotnet/api/System.Double 'System.Double')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Func-4 'System.Func`4')  
some function  
- 1st argument: position in physical space  
- 2nd argument: values of fields in [U](DGField_ProjectFunction_2ycr5ek42TmOPyR2TNOAnQ.md#BoSSS_Foundation_DGField_ProjectFunction(double_System_Func_ilPSP_Vector_double___int_double__BoSSS_Foundation_Quadrature_CellQuadratureScheme_BoSSS_Foundation_DGField__)_U 'BoSSS.Foundation.DGField.ProjectFunction(double, System.Func&lt;ilPSP.Vector,double[],int,double&gt;, BoSSS.Foundation.Quadrature.CellQuadratureScheme, BoSSS.Foundation.DGField[]).U') at respective position  
- 3rd argument: cell index  
- return value: value of function that should be projected at the respective position  
  
<a name='BoSSS_Foundation_DGField_ProjectFunction(double_System_Func_ilPSP_Vector_double___int_double__BoSSS_Foundation_Quadrature_CellQuadratureScheme_BoSSS_Foundation_DGField__)_cqs'></a>
`cqs` [CellQuadratureScheme](CellQuadratureScheme.md 'BoSSS.Foundation.Quadrature.CellQuadratureScheme')  
cell quadrature scheme: domain and quadrature rule  
  
<a name='BoSSS_Foundation_DGField_ProjectFunction(double_System_Func_ilPSP_Vector_double___int_double__BoSSS_Foundation_Quadrature_CellQuadratureScheme_BoSSS_Foundation_DGField__)_U'></a>
`U` [DGField](DGField.md 'BoSSS.Foundation.DGField')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
arguments for [f](DGField_ProjectFunction_2ycr5ek42TmOPyR2TNOAnQ.md#BoSSS_Foundation_DGField_ProjectFunction(double_System_Func_ilPSP_Vector_double___int_double__BoSSS_Foundation_Quadrature_CellQuadratureScheme_BoSSS_Foundation_DGField__)_f 'BoSSS.Foundation.DGField.ProjectFunction(double, System.Func&lt;ilPSP.Vector,double[],int,double&gt;, BoSSS.Foundation.Quadrature.CellQuadratureScheme, BoSSS.Foundation.DGField[]).f')
  
