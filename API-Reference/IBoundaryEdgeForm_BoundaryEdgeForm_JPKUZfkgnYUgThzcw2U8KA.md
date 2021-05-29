#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation](BoSSS_Foundation.md 'BoSSS.Foundation').[IBoundaryEdgeForm](IBoundaryEdgeForm.md 'BoSSS.Foundation.IBoundaryEdgeForm')
## IBoundaryEdgeForm.BoundaryEdgeForm(CommonParamsBnd, double[], double[,], double, double[]) Method
The form which is integrated over boundary edges.  
```csharp
double BoundaryEdgeForm(ref BoSSS.Foundation.CommonParamsBnd inp, double[] _uA, double[,] _Grad_uA, double _vA, double[] _Grad_vA);
```
#### Parameters
<a name='BoSSS_Foundation_IBoundaryEdgeForm_BoundaryEdgeForm(BoSSS_Foundation_CommonParamsBnd_double___double____double_double__)_inp'></a>
`inp` [CommonParamsBnd](CommonParamsBnd.md 'BoSSS.Foundation.CommonParamsBnd')  
  
<a name='BoSSS_Foundation_IBoundaryEdgeForm_BoundaryEdgeForm(BoSSS_Foundation_CommonParamsBnd_double___double____double_double__)__uA'></a>
`_uA` [System.Double](https://docs.microsoft.com/en-us/dotnet/api/System.Double 'System.Double')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
value of trial function on IN-cell
  
<a name='BoSSS_Foundation_IBoundaryEdgeForm_BoundaryEdgeForm(BoSSS_Foundation_CommonParamsBnd_double___double____double_double__)__Grad_uA'></a>
`_Grad_uA` [System.Double](https://docs.microsoft.com/en-us/dotnet/api/System.Double 'System.Double')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
gradient of trial function on IN-cell
  
<a name='BoSSS_Foundation_IBoundaryEdgeForm_BoundaryEdgeForm(BoSSS_Foundation_CommonParamsBnd_double___double____double_double__)__vA'></a>
`_vA` [System.Double](https://docs.microsoft.com/en-us/dotnet/api/System.Double 'System.Double')  
value of test function on IN-cell
  
<a name='BoSSS_Foundation_IBoundaryEdgeForm_BoundaryEdgeForm(BoSSS_Foundation_CommonParamsBnd_double___double____double_double__)__Grad_vA'></a>
`_Grad_vA` [System.Double](https://docs.microsoft.com/en-us/dotnet/api/System.Double 'System.Double')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
gradient of test function on IN-cell
  
#### Returns
[System.Double](https://docs.microsoft.com/en-us/dotnet/api/System.Double 'System.Double')  
