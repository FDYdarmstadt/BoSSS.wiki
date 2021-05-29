#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation](BoSSS_Foundation.md 'BoSSS.Foundation').[IVolumeSource_V](IVolumeSource_V.md 'BoSSS.Foundation.IVolumeSource_V')
## IVolumeSource_V.Form(VolumFormParams, MultidimensionalArray) Method
the values of \f$ f(\vec{x}) \f$  
```csharp
void Form(ref BoSSS.Foundation.VolumFormParams prm, ilPSP.MultidimensionalArray V);
```
#### Parameters
<a name='BoSSS_Foundation_IVolumeSource_V_Form(BoSSS_Foundation_VolumFormParams_ilPSP_MultidimensionalArray)_prm'></a>
`prm` [VolumFormParams](VolumFormParams.md 'BoSSS.Foundation.VolumFormParams')  
parameters on which the form may depend
  
<a name='BoSSS_Foundation_IVolumeSource_V_Form(BoSSS_Foundation_VolumFormParams_ilPSP_MultidimensionalArray)_V'></a>
`V` [ilPSP.MultidimensionalArray](https://docs.microsoft.com/en-us/dotnet/api/ilPSP.MultidimensionalArray 'ilPSP.MultidimensionalArray')  
Output: the values of \f$ f(\vec{x}) \f$ <br />  
1st index: cell index <br />  
2nd index: quadrature node <br />
  
