#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation](BoSSS_Foundation.md 'BoSSS.Foundation').[IVolumeForm](IVolumeForm.md 'BoSSS.Foundation.IVolumeForm')
## IVolumeForm.VolumeForm(CommonParamsVol, double[], double[,], double, double[]) Method
bilinear form on volume integrals.  
```csharp
double VolumeForm(ref BoSSS.Foundation.CommonParamsVol cpv, double[] U, double[,] GradU, double V, double[] GradV);
```
#### Parameters
<a name='BoSSS_Foundation_IVolumeForm_VolumeForm(BoSSS_Foundation_CommonParamsVol_double___double____double_double__)_cpv'></a>
`cpv` [CommonParamsVol](CommonParamsVol.md 'BoSSS.Foundation.CommonParamsVol')  
  
<a name='BoSSS_Foundation_IVolumeForm_VolumeForm(BoSSS_Foundation_CommonParamsVol_double___double____double_double__)_U'></a>
`U` [System.Double](https://docs.microsoft.com/en-us/dotnet/api/System.Double 'System.Double')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
value of trial function
  
<a name='BoSSS_Foundation_IVolumeForm_VolumeForm(BoSSS_Foundation_CommonParamsVol_double___double____double_double__)_GradU'></a>
`GradU` [System.Double](https://docs.microsoft.com/en-us/dotnet/api/System.Double 'System.Double')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
gradient of trial function
  
<a name='BoSSS_Foundation_IVolumeForm_VolumeForm(BoSSS_Foundation_CommonParamsVol_double___double____double_double__)_V'></a>
`V` [System.Double](https://docs.microsoft.com/en-us/dotnet/api/System.Double 'System.Double')  
value of test function
  
<a name='BoSSS_Foundation_IVolumeForm_VolumeForm(BoSSS_Foundation_CommonParamsVol_double___double____double_double__)_GradV'></a>
`GradV` [System.Double](https://docs.microsoft.com/en-us/dotnet/api/System.Double 'System.Double')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
gradient of test function
  
#### Returns
[System.Double](https://docs.microsoft.com/en-us/dotnet/api/System.Double 'System.Double')  
