#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation](BoSSS_Foundation.md 'BoSSS.Foundation').[IVolumeForm_GradUxGradV](IVolumeForm_GradUxGradV.md 'BoSSS.Foundation.IVolumeForm_GradUxGradV')
## IVolumeForm_GradUxGradV.Form(VolumFormParams, MultidimensionalArray) Method
the values of \f$ \vec{\vec{f}}_{l}(\vec{x}) \f$  
```csharp
void Form(ref BoSSS.Foundation.VolumFormParams prm, ilPSP.MultidimensionalArray GradUxGradV);
```
#### Parameters
<a name='BoSSS_Foundation_IVolumeForm_GradUxGradV_Form(BoSSS_Foundation_VolumFormParams_ilPSP_MultidimensionalArray)_prm'></a>
`prm` [VolumFormParams](VolumFormParams.md 'BoSSS.Foundation.VolumFormParams')  
parameters on which the form may depend
  
<a name='BoSSS_Foundation_IVolumeForm_GradUxGradV_Form(BoSSS_Foundation_VolumFormParams_ilPSP_MultidimensionalArray)_GradUxGradV'></a>
`GradUxGradV` [ilPSP.MultidimensionalArray](https://docs.microsoft.com/en-us/dotnet/api/ilPSP.MultidimensionalArray 'ilPSP.MultidimensionalArray')  
Output: the values of \f$ \vec{\vec{f}}_{l}(\vec{x}) \f$ <br />  
1st index: cell index <br />  
2nd index: quadrature node <br />  
3rd index: correlates with argument ordering, i.e. index \f$ l \f$, of trial function;   
           see [ArgumentOrdering](IEquationComponent_ArgumentOrdering.md 'BoSSS.Foundation.IEquationComponent.ArgumentOrdering')<br />  
4th index: row index of \f$ \vec{\vec{f}}_{l}(\vec{x}) \f$, i.e. correlates with   
           component index of test function gradient \f$ \nabla v \f$  
5th index: column index of \f$ \vec{\vec{f}}_{l}(\vec{x}) \f$, i.e. correlates with   
           component index of trial function gradient \f$ \nabla u_l \f$  
  
