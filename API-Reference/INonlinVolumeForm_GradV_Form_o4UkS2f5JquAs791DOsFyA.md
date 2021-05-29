#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation](BoSSS_Foundation.md 'BoSSS.Foundation').[INonlinVolumeForm_GradV](INonlinVolumeForm_GradV.md 'BoSSS.Foundation.INonlinVolumeForm_GradV')
## INonlinVolumeForm_GradV.Form(VolumFormParams, MultidimensionalArray[], MultidimensionalArray[], MultidimensionalArray) Method
the values of \f$ \vec{f}(\vec{x},U,\nabla U) \f$   
```csharp
void Form(ref BoSSS.Foundation.VolumFormParams prm, ilPSP.MultidimensionalArray[] U, ilPSP.MultidimensionalArray[] GradU, ilPSP.MultidimensionalArray f);
```
#### Parameters
<a name='BoSSS_Foundation_INonlinVolumeForm_GradV_Form(BoSSS_Foundation_VolumFormParams_ilPSP_MultidimensionalArray___ilPSP_MultidimensionalArray___ilPSP_MultidimensionalArray)_prm'></a>
`prm` [VolumFormParams](VolumFormParams.md 'BoSSS.Foundation.VolumFormParams')  
parameters on which the form may depend
  
<a name='BoSSS_Foundation_INonlinVolumeForm_GradV_Form(BoSSS_Foundation_VolumFormParams_ilPSP_MultidimensionalArray___ilPSP_MultidimensionalArray___ilPSP_MultidimensionalArray)_U'></a>
`U` [ilPSP.MultidimensionalArray](https://docs.microsoft.com/en-us/dotnet/api/ilPSP.MultidimensionalArray 'ilPSP.MultidimensionalArray')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
Input: the values of \f$ U \f$ <br />  
1st index: correlates with argument ordering, i.e. index \f$ l \f$ , of trial function;   
           see [ArgumentOrdering](IEquationComponent_ArgumentOrdering.md 'BoSSS.Foundation.IEquationComponent.ArgumentOrdering')<br />  
2nd index: cell index <br />  
3rd index: quadrature node <br />
  
<a name='BoSSS_Foundation_INonlinVolumeForm_GradV_Form(BoSSS_Foundation_VolumFormParams_ilPSP_MultidimensionalArray___ilPSP_MultidimensionalArray___ilPSP_MultidimensionalArray)_GradU'></a>
`GradU` [ilPSP.MultidimensionalArray](https://docs.microsoft.com/en-us/dotnet/api/ilPSP.MultidimensionalArray 'ilPSP.MultidimensionalArray')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
Input: the values of \f$ \nabla U \f$ <br />  
1st index: correlates with argument ordering, i.e. index \f$ l \f$ , of trial function;   
           see [ArgumentOrdering](IEquationComponent_ArgumentOrdering.md 'BoSSS.Foundation.IEquationComponent.ArgumentOrdering')<br />  
2nd index: cell index <br />  
3rd index: quadrature node <br />  
4th index: spatial direction of derivative  
  
<a name='BoSSS_Foundation_INonlinVolumeForm_GradV_Form(BoSSS_Foundation_VolumFormParams_ilPSP_MultidimensionalArray___ilPSP_MultidimensionalArray___ilPSP_MultidimensionalArray)_f'></a>
`f` [ilPSP.MultidimensionalArray](https://docs.microsoft.com/en-us/dotnet/api/ilPSP.MultidimensionalArray 'ilPSP.MultidimensionalArray')  
Output: the values of \f$ \vec{f}(\vec{x},U,\nabla U) \f$  <br />  
1st index: cell index <br />  
2nd index: quadrature node <br />  
3rd index: vector-component of \f$ \vec{f} \f$  <br />
  
