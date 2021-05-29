#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation](BoSSS_Foundation.md 'BoSSS.Foundation').[IVolumeForm_GradUxV](IVolumeForm_GradUxV.md 'BoSSS.Foundation.IVolumeForm_GradUxV')
## IVolumeForm_GradUxV.Form(VolumFormParams, MultidimensionalArray) Method
the values of \f$ \vec{f}_{l}(\vec{x}) \f$  
```csharp
void Form(ref BoSSS.Foundation.VolumFormParams prm, ilPSP.MultidimensionalArray GradUxV);
```
#### Parameters
<a name='BoSSS_Foundation_IVolumeForm_GradUxV_Form(BoSSS_Foundation_VolumFormParams_ilPSP_MultidimensionalArray)_prm'></a>
`prm` [VolumFormParams](VolumFormParams.md 'BoSSS.Foundation.VolumFormParams')  
parameters on which the form may depend
  
<a name='BoSSS_Foundation_IVolumeForm_GradUxV_Form(BoSSS_Foundation_VolumFormParams_ilPSP_MultidimensionalArray)_GradUxV'></a>
`GradUxV` [ilPSP.MultidimensionalArray](https://docs.microsoft.com/en-us/dotnet/api/ilPSP.MultidimensionalArray 'ilPSP.MultidimensionalArray')  
Output: the values of \f$ \vec{f}_{l}(\vec{x}) \f$   
 - 1st index: cell index   
 - 2nd index: quadrature node   
 - 3rd index: correlates with argument ordering, i.e. index \f$ l \f$, of trial function;   
           see [ArgumentOrdering](IEquationComponent_ArgumentOrdering.md 'BoSSS.Foundation.IEquationComponent.ArgumentOrdering')   
 - 4th index: component index of \f$ \vec{f}_{l}(\vec{x}) \f$, i.e. correlates with   
           component index of trial function gradient \f$ \nabla u_l \f$  
  
