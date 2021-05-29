#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation](BoSSS_Foundation.md 'BoSSS.Foundation').[IVolumeForm_UxV](IVolumeForm_UxV.md 'BoSSS.Foundation.IVolumeForm_UxV')
## IVolumeForm_UxV.Form(VolumFormParams, MultidimensionalArray) Method
the values of \f$ {f}_{l}(\vec{x}) \f$  
```csharp
void Form(ref BoSSS.Foundation.VolumFormParams prm, ilPSP.MultidimensionalArray UxV);
```
#### Parameters
<a name='BoSSS_Foundation_IVolumeForm_UxV_Form(BoSSS_Foundation_VolumFormParams_ilPSP_MultidimensionalArray)_prm'></a>
`prm` [VolumFormParams](VolumFormParams.md 'BoSSS.Foundation.VolumFormParams')  
parameters on which the form may depend
  
<a name='BoSSS_Foundation_IVolumeForm_UxV_Form(BoSSS_Foundation_VolumFormParams_ilPSP_MultidimensionalArray)_UxV'></a>
`UxV` [ilPSP.MultidimensionalArray](https://docs.microsoft.com/en-us/dotnet/api/ilPSP.MultidimensionalArray 'ilPSP.MultidimensionalArray')  
Output: the values of \f$ f_l(\vec{x}) \f$   
- 1st index: cell index   
- 2nd index: quadrature node   
- 3rd index: correlates with argument ordering, i.e. index \f$ l \f$, of trial function; see [ArgumentOrdering](IEquationComponent_ArgumentOrdering.md 'BoSSS.Foundation.IEquationComponent.ArgumentOrdering')
  
