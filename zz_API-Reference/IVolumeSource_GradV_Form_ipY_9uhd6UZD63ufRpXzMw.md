#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation](BoSSS_Foundation.md 'BoSSS.Foundation').[IVolumeSource_GradV](IVolumeSource_GradV.md 'BoSSS.Foundation.IVolumeSource_GradV')
## IVolumeSource_GradV.Form(VolumFormParams, MultidimensionalArray) Method
the values of \f$ \vec{f}(\vec{x}) \f$  
```csharp
void Form(ref BoSSS.Foundation.VolumFormParams prm, ilPSP.MultidimensionalArray GradV);
```
#### Parameters
<a name='BoSSS_Foundation_IVolumeSource_GradV_Form(BoSSS_Foundation_VolumFormParams_ilPSP_MultidimensionalArray)_prm'></a>
`prm` [VolumFormParams](VolumFormParams.md 'BoSSS.Foundation.VolumFormParams')  
parameters on which the form may depend
  
<a name='BoSSS_Foundation_IVolumeSource_GradV_Form(BoSSS_Foundation_VolumFormParams_ilPSP_MultidimensionalArray)_GradV'></a>
`GradV` [ilPSP.MultidimensionalArray](https://docs.microsoft.com/en-us/dotnet/api/ilPSP.MultidimensionalArray 'ilPSP.MultidimensionalArray')  
Output: the values of \f$ \vec{f}(\vec{x}) \f$ <br />  
1st index: cell index <br />  
2nd index: quadrature node <br />  
3rd index: component index/spatial direction  
           of \f$ \vec{f}(\vec{x}) \f$, i.e. correlates with   
           component index of test function gradient \f$ \nabla v \f$  
  
