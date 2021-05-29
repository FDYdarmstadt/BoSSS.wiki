#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation](BoSSS_Foundation.md 'BoSSS.Foundation').[IInnerEdgeForm](IInnerEdgeForm.md 'BoSSS.Foundation.IInnerEdgeForm')
## IInnerEdgeForm.InnerEdgeForm(CommonParams, double[], double[], double[,], double[,], double, double, double[], double[]) Method
The form which is integrated over interior edges  
```csharp
double InnerEdgeForm(ref BoSSS.Foundation.CommonParams inp, double[] _uIN, double[] _uOUT, double[,] _Grad_uIN, double[,] _Grad_uOUT, double _vIN, double _vOUT, double[] _Grad_vIN, double[] _Grad_vOUT);
```
#### Parameters
<a name='BoSSS_Foundation_IInnerEdgeForm_InnerEdgeForm(BoSSS_Foundation_CommonParams_double___double___double____double____double_double_double___double__)_inp'></a>
`inp` [CommonParams](CommonParams.md 'BoSSS.Foundation.CommonParams')  
  
<a name='BoSSS_Foundation_IInnerEdgeForm_InnerEdgeForm(BoSSS_Foundation_CommonParams_double___double___double____double____double_double_double___double__)__uIN'></a>
`_uIN` [System.Double](https://docs.microsoft.com/en-us/dotnet/api/System.Double 'System.Double')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
value of trial function on IN-cell
  
<a name='BoSSS_Foundation_IInnerEdgeForm_InnerEdgeForm(BoSSS_Foundation_CommonParams_double___double___double____double____double_double_double___double__)__uOUT'></a>
`_uOUT` [System.Double](https://docs.microsoft.com/en-us/dotnet/api/System.Double 'System.Double')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
value of trial function on OUT-cell
  
<a name='BoSSS_Foundation_IInnerEdgeForm_InnerEdgeForm(BoSSS_Foundation_CommonParams_double___double___double____double____double_double_double___double__)__Grad_uIN'></a>
`_Grad_uIN` [System.Double](https://docs.microsoft.com/en-us/dotnet/api/System.Double 'System.Double')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
gradient of trial function on IN-cell
  
<a name='BoSSS_Foundation_IInnerEdgeForm_InnerEdgeForm(BoSSS_Foundation_CommonParams_double___double___double____double____double_double_double___double__)__Grad_uOUT'></a>
`_Grad_uOUT` [System.Double](https://docs.microsoft.com/en-us/dotnet/api/System.Double 'System.Double')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
gradient of trial function on OUT-cell
  
<a name='BoSSS_Foundation_IInnerEdgeForm_InnerEdgeForm(BoSSS_Foundation_CommonParams_double___double___double____double____double_double_double___double__)__vIN'></a>
`_vIN` [System.Double](https://docs.microsoft.com/en-us/dotnet/api/System.Double 'System.Double')  
value of test function on IN-cell
  
<a name='BoSSS_Foundation_IInnerEdgeForm_InnerEdgeForm(BoSSS_Foundation_CommonParams_double___double___double____double____double_double_double___double__)__vOUT'></a>
`_vOUT` [System.Double](https://docs.microsoft.com/en-us/dotnet/api/System.Double 'System.Double')  
value of test function on OUT-cell
  
<a name='BoSSS_Foundation_IInnerEdgeForm_InnerEdgeForm(BoSSS_Foundation_CommonParams_double___double___double____double____double_double_double___double__)__Grad_vIN'></a>
`_Grad_vIN` [System.Double](https://docs.microsoft.com/en-us/dotnet/api/System.Double 'System.Double')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
gradient of test function on IN-cell
  
<a name='BoSSS_Foundation_IInnerEdgeForm_InnerEdgeForm(BoSSS_Foundation_CommonParams_double___double___double____double____double_double_double___double__)__Grad_vOUT'></a>
`_Grad_vOUT` [System.Double](https://docs.microsoft.com/en-us/dotnet/api/System.Double 'System.Double')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
gradient of test function on OUT-cell
  
#### Returns
[System.Double](https://docs.microsoft.com/en-us/dotnet/api/System.Double 'System.Double')  
