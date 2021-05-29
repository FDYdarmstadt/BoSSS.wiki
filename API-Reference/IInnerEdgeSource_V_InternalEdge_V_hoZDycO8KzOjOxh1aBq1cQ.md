#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation](BoSSS_Foundation.md 'BoSSS.Foundation').[IInnerEdgeSource_V](IInnerEdgeSource_V.md 'BoSSS.Foundation.IInnerEdgeSource_V')
## IInnerEdgeSource_V.InternalEdge_V(EdgeFormParams, MultidimensionalArray) Method
the point-wise source term \f$ f_{i}(\vec{x})\f$  on interior edges \f$ \Gamma_{\mathrm{int}}\f$ .  
```csharp
void InternalEdge_V(ref BoSSS.Foundation.EdgeFormParams efp, ilPSP.MultidimensionalArray V);
```
#### Parameters
<a name='BoSSS_Foundation_IInnerEdgeSource_V_InternalEdge_V(BoSSS_Foundation_EdgeFormParams_ilPSP_MultidimensionalArray)_efp'></a>
`efp` [EdgeFormParams](EdgeFormParams.md 'BoSSS.Foundation.EdgeFormParams')  
parameters on which  \f$ f\f$  may depend on.
  
<a name='BoSSS_Foundation_IInnerEdgeSource_V_InternalEdge_V(BoSSS_Foundation_EdgeFormParams_ilPSP_MultidimensionalArray)_V'></a>
`V` [ilPSP.MultidimensionalArray](https://docs.microsoft.com/en-us/dotnet/api/ilPSP.MultidimensionalArray 'ilPSP.MultidimensionalArray')  
Output: the value of \f$ f(\vec{x})\f$ , which will be multiplied with the test function gradient. <br />  
1st index: edge index<br />  
2nd index: quadrature node<br />  
3rd index: in and out - coefficients with respect to test function, i.e. index \f$ i\f$   
           ('V': index 0 corresponds to IN-cell, index 1 corresponds to OUT-cell). <br />
  
