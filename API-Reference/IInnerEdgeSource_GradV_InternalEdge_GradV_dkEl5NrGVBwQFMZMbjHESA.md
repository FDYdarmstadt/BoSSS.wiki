#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation](BoSSS_Foundation.md 'BoSSS.Foundation').[IInnerEdgeSource_GradV](IInnerEdgeSource_GradV.md 'BoSSS.Foundation.IInnerEdgeSource_GradV')
## IInnerEdgeSource_GradV.InternalEdge_GradV(EdgeFormParams, MultidimensionalArray) Method
the point-wise source term \f$ \vec{f}_{i}(\vec{x})\f$  on interior edges \f$ \Gamma_{\mathrm{int}}\f$ .  
```csharp
void InternalEdge_GradV(ref BoSSS.Foundation.EdgeFormParams efp, ilPSP.MultidimensionalArray GradV);
```
#### Parameters
<a name='BoSSS_Foundation_IInnerEdgeSource_GradV_InternalEdge_GradV(BoSSS_Foundation_EdgeFormParams_ilPSP_MultidimensionalArray)_efp'></a>
`efp` [EdgeFormParams](EdgeFormParams.md 'BoSSS.Foundation.EdgeFormParams')  
parameters on which  \f$ \vec{f}\f$  may depend on.
  
<a name='BoSSS_Foundation_IInnerEdgeSource_GradV_InternalEdge_GradV(BoSSS_Foundation_EdgeFormParams_ilPSP_MultidimensionalArray)_GradV'></a>
`GradV` [ilPSP.MultidimensionalArray](https://docs.microsoft.com/en-us/dotnet/api/ilPSP.MultidimensionalArray 'ilPSP.MultidimensionalArray')  
Output: the value of \f$ \vec{f}_{i}(\vec{x})\f$ , which will be multiplied with the test function gradient.  
- 1st index: edge index  
- 2nd index: quadrature node  
- 3rd index: in and out - coefficients with respect to test function, i.e. index \f$ i\f$   
             ('V': index 0 corresponds to IN-cell, index 1 corresponds to OUT-cell).  
- 4th index: spatial direction of test function ('V') gradient <br />
  
