#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation](BoSSS_Foundation.md 'BoSSS.Foundation').[IBoundaryEdgeSource_V](IBoundaryEdgeSource_V.md 'BoSSS.Foundation.IBoundaryEdgeSource_V')
## IBoundaryEdgeSource_V.BoundaryEdge_V(EdgeFormParams, MultidimensionalArray) Method
the point-wise source term \f$ f_{0}(\vec{x}) \f$  on boundary edges \f$ \partial \Omega\f$ .  
```csharp
void BoundaryEdge_V(ref BoSSS.Foundation.EdgeFormParams efp, ilPSP.MultidimensionalArray V);
```
#### Parameters
<a name='BoSSS_Foundation_IBoundaryEdgeSource_V_BoundaryEdge_V(BoSSS_Foundation_EdgeFormParams_ilPSP_MultidimensionalArray)_efp'></a>
`efp` [EdgeFormParams](EdgeFormParams.md 'BoSSS.Foundation.EdgeFormParams')  
parameters on which  \f$ f\f$  may depend on.
  
<a name='BoSSS_Foundation_IBoundaryEdgeSource_V_BoundaryEdge_V(BoSSS_Foundation_EdgeFormParams_ilPSP_MultidimensionalArray)_V'></a>
`V` [ilPSP.MultidimensionalArray](https://docs.microsoft.com/en-us/dotnet/api/ilPSP.MultidimensionalArray 'ilPSP.MultidimensionalArray')  
Output: the value of \f$ f(\vec{x})\f$ , which will be multiplied with the test function gradient. <br />  
The value of the test function.<br />  
1st index: edge index<br />  
2nd index: quadrature node<br />
  
