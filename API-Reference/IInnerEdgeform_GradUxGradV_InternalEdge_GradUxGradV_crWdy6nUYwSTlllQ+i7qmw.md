#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation](BoSSS_Foundation.md 'BoSSS.Foundation').[IInnerEdgeform_GradUxGradV](IInnerEdgeform_GradUxGradV.md 'BoSSS.Foundation.IInnerEdgeform_GradUxGradV')
## IInnerEdgeform_GradUxGradV.InternalEdge_GradUxGradV(EdgeFormParams, MultidimensionalArray) Method
the values of \f$ \vec{f}_{i \ j \ l}(\vec{x}) \f$   on interior edges on \f$ \Gamma_{\mathrm{int}} \f$ .  
```csharp
void InternalEdge_GradUxGradV(ref BoSSS.Foundation.EdgeFormParams efp, ilPSP.MultidimensionalArray GradUxGradV);
```
#### Parameters
<a name='BoSSS_Foundation_IInnerEdgeform_GradUxGradV_InternalEdge_GradUxGradV(BoSSS_Foundation_EdgeFormParams_ilPSP_MultidimensionalArray)_efp'></a>
`efp` [EdgeFormParams](EdgeFormParams.md 'BoSSS.Foundation.EdgeFormParams')  
  
<a name='BoSSS_Foundation_IInnerEdgeform_GradUxGradV_InternalEdge_GradUxGradV(BoSSS_Foundation_EdgeFormParams_ilPSP_MultidimensionalArray)_GradUxGradV'></a>
`GradUxGradV` [ilPSP.MultidimensionalArray](https://docs.microsoft.com/en-us/dotnet/api/ilPSP.MultidimensionalArray 'ilPSP.MultidimensionalArray')  
Output: the value of \f$ \vec{f}_{i \ j \ l}(\vec{x}) \f$  <br />  
1st index: edge index<br />  
2nd index: quadrature node<br />  
3rd index: in and out - coefficients with respect to trial function, i.e. index \f$ i \f$   
           ('U': index 0 corresponds to IN-cell, index 1 corresponds to OUT-cell). <br />  
4th index: in and out - coefficients with respect to test function, i.e. index \f$ j \f$   
           ('V': index 0 corresponds to IN-cell, index 1 corresponds to OUT-cell). <br />  
5th index: correlates with argument ordering, i.e. index \f$ l\f$ , of trial function;   
           see [ArgumentOrdering](IEquationComponent_ArgumentOrdering.md 'BoSSS.Foundation.IEquationComponent.ArgumentOrdering')<br />  
6th index: spatial direction of test function ('U') gradient  <br />  
7th index: spatial direction of test function ('V') gradient  <br />
  
