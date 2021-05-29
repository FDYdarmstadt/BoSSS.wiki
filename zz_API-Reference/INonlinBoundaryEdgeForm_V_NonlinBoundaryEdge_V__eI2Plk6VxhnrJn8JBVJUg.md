#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation](BoSSS_Foundation.md 'BoSSS.Foundation').[INonlinBoundaryEdgeForm_V](INonlinBoundaryEdgeForm_V.md 'BoSSS.Foundation.INonlinBoundaryEdgeForm_V')
## INonlinBoundaryEdgeForm_V.NonlinBoundaryEdge_V(EdgeFormParams, MultidimensionalArray[], MultidimensionalArray[], MultidimensionalArray) Method
the values of \f$ {f}^\mathrm{in}(\ldots)\f$   on boundary edges on \f$ \partial \Omega\f$ .  
```csharp
void NonlinBoundaryEdge_V(ref BoSSS.Foundation.EdgeFormParams efp, ilPSP.MultidimensionalArray[] Uin, ilPSP.MultidimensionalArray[] GradUin, ilPSP.MultidimensionalArray fin);
```
#### Parameters
<a name='BoSSS_Foundation_INonlinBoundaryEdgeForm_V_NonlinBoundaryEdge_V(BoSSS_Foundation_EdgeFormParams_ilPSP_MultidimensionalArray___ilPSP_MultidimensionalArray___ilPSP_MultidimensionalArray)_efp'></a>
`efp` [EdgeFormParams](EdgeFormParams.md 'BoSSS.Foundation.EdgeFormParams')  
  
<a name='BoSSS_Foundation_INonlinBoundaryEdgeForm_V_NonlinBoundaryEdge_V(BoSSS_Foundation_EdgeFormParams_ilPSP_MultidimensionalArray___ilPSP_MultidimensionalArray___ilPSP_MultidimensionalArray)_Uin'></a>
`Uin` [ilPSP.MultidimensionalArray](https://docs.microsoft.com/en-us/dotnet/api/ilPSP.MultidimensionalArray 'ilPSP.MultidimensionalArray')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
input: the values of \f$ U^\mathrm{in}\f$ <br />  
1st index: component index of \f$ U\f$ <br />  
2nd index: edge index<br />  
3rd index: quadrature node<br />
  
<a name='BoSSS_Foundation_INonlinBoundaryEdgeForm_V_NonlinBoundaryEdge_V(BoSSS_Foundation_EdgeFormParams_ilPSP_MultidimensionalArray___ilPSP_MultidimensionalArray___ilPSP_MultidimensionalArray)_GradUin'></a>
`GradUin` [ilPSP.MultidimensionalArray](https://docs.microsoft.com/en-us/dotnet/api/ilPSP.MultidimensionalArray 'ilPSP.MultidimensionalArray')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
input: the values of \f$ \nabla U^\mathrm{in}\f$ <br />  
1st index: component index of \f$ U\f$ <br />  
2nd index: edge index<br />  
3rd index: quadrature node<br />  
4th index: spatial direction of derivative<br />
  
<a name='BoSSS_Foundation_INonlinBoundaryEdgeForm_V_NonlinBoundaryEdge_V(BoSSS_Foundation_EdgeFormParams_ilPSP_MultidimensionalArray___ilPSP_MultidimensionalArray___ilPSP_MultidimensionalArray)_fin'></a>
`fin` [ilPSP.MultidimensionalArray](https://docs.microsoft.com/en-us/dotnet/api/ilPSP.MultidimensionalArray 'ilPSP.MultidimensionalArray')  
output: the values of \f$ {f}^\mathrm{in}(\ldots)\f$ :<br />  
1st index: edge index<br />  
2nd index: quadrature node<br />
  
