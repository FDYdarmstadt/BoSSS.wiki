#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation](BoSSS_Foundation.md 'BoSSS.Foundation').[INonlinBoundaryEdgeForm_GradV](INonlinBoundaryEdgeForm_GradV.md 'BoSSS.Foundation.INonlinBoundaryEdgeForm_GradV')
## INonlinBoundaryEdgeForm_GradV.NonlinBoundaryEdge_GradV(EdgeFormParams, MultidimensionalArray[], MultidimensionalArray[], MultidimensionalArray) Method
the values of \f$ \vec{f}_{0}(\ldots)\f$   on boundary edges on \f$ \partial \Omega\f$ .  
```csharp
void NonlinBoundaryEdge_GradV(ref BoSSS.Foundation.EdgeFormParams efp, ilPSP.MultidimensionalArray[] Uin, ilPSP.MultidimensionalArray[] GradUin, ilPSP.MultidimensionalArray f);
```
#### Parameters
<a name='BoSSS_Foundation_INonlinBoundaryEdgeForm_GradV_NonlinBoundaryEdge_GradV(BoSSS_Foundation_EdgeFormParams_ilPSP_MultidimensionalArray___ilPSP_MultidimensionalArray___ilPSP_MultidimensionalArray)_efp'></a>
`efp` [EdgeFormParams](EdgeFormParams.md 'BoSSS.Foundation.EdgeFormParams')  
  
<a name='BoSSS_Foundation_INonlinBoundaryEdgeForm_GradV_NonlinBoundaryEdge_GradV(BoSSS_Foundation_EdgeFormParams_ilPSP_MultidimensionalArray___ilPSP_MultidimensionalArray___ilPSP_MultidimensionalArray)_Uin'></a>
`Uin` [ilPSP.MultidimensionalArray](https://docs.microsoft.com/en-us/dotnet/api/ilPSP.MultidimensionalArray 'ilPSP.MultidimensionalArray')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
input: the values of \f$ U^\mathrm{in}\f$ <br />  
1st index: component index of \f$ U\f$ <br />  
2nd index: edge index<br />  
3rd index: quadrature node<br />
  
<a name='BoSSS_Foundation_INonlinBoundaryEdgeForm_GradV_NonlinBoundaryEdge_GradV(BoSSS_Foundation_EdgeFormParams_ilPSP_MultidimensionalArray___ilPSP_MultidimensionalArray___ilPSP_MultidimensionalArray)_GradUin'></a>
`GradUin` [ilPSP.MultidimensionalArray](https://docs.microsoft.com/en-us/dotnet/api/ilPSP.MultidimensionalArray 'ilPSP.MultidimensionalArray')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
input: the values of \f$ \nabla U^\mathrm{in}\f$   
- 1st index: component index of \f$ U\f$   
- 2nd index: edge index  
- 3rd index: quadrature node  
- 4th index: spatial direction of derivative  
  
<a name='BoSSS_Foundation_INonlinBoundaryEdgeForm_GradV_NonlinBoundaryEdge_GradV(BoSSS_Foundation_EdgeFormParams_ilPSP_MultidimensionalArray___ilPSP_MultidimensionalArray___ilPSP_MultidimensionalArray)_f'></a>
`f` [ilPSP.MultidimensionalArray](https://docs.microsoft.com/en-us/dotnet/api/ilPSP.MultidimensionalArray 'ilPSP.MultidimensionalArray')  
output: the values of \f$ {f}_{0}(\ldots)\f$ :<br />  
1st index: edge index<br />  
2nd index: quadrature node<br />  
3rd index: component index of  \f$ \vec{f}_{i}(\ldots)\f$ . <br />
  
