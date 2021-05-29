#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation](BoSSS_Foundation.md 'BoSSS.Foundation').[INonlinInnerEdgeForm_V](INonlinInnerEdgeForm_V.md 'BoSSS.Foundation.INonlinInnerEdgeForm_V')
## INonlinInnerEdgeForm_V.NonlinInternalEdge_V(EdgeFormParams, MultidimensionalArray[], MultidimensionalArray[], MultidimensionalArray[], MultidimensionalArray[], MultidimensionalArray, MultidimensionalArray) Method
the values of \f$ {f}^{*}(\ldots) \f$ on interior edges on \f$ \Gamma_{\mathrm{int}}\f$ .  
```csharp
void NonlinInternalEdge_V(ref BoSSS.Foundation.EdgeFormParams efp, ilPSP.MultidimensionalArray[] Uin, ilPSP.MultidimensionalArray[] Uout, ilPSP.MultidimensionalArray[] GradUin, ilPSP.MultidimensionalArray[] GradUout, ilPSP.MultidimensionalArray fin, ilPSP.MultidimensionalArray fot);
```
#### Parameters
<a name='BoSSS_Foundation_INonlinInnerEdgeForm_V_NonlinInternalEdge_V(BoSSS_Foundation_EdgeFormParams_ilPSP_MultidimensionalArray___ilPSP_MultidimensionalArray___ilPSP_MultidimensionalArray___ilPSP_MultidimensionalArray___ilPSP_MultidimensionalArray_ilPSP_MultidimensionalArray)_efp'></a>
`efp` [EdgeFormParams](EdgeFormParams.md 'BoSSS.Foundation.EdgeFormParams')  
  
<a name='BoSSS_Foundation_INonlinInnerEdgeForm_V_NonlinInternalEdge_V(BoSSS_Foundation_EdgeFormParams_ilPSP_MultidimensionalArray___ilPSP_MultidimensionalArray___ilPSP_MultidimensionalArray___ilPSP_MultidimensionalArray___ilPSP_MultidimensionalArray_ilPSP_MultidimensionalArray)_Uin'></a>
`Uin` [ilPSP.MultidimensionalArray](https://docs.microsoft.com/en-us/dotnet/api/ilPSP.MultidimensionalArray 'ilPSP.MultidimensionalArray')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
- input: the values of \f$ U^\mathrm{in}\f$   
- 1st index: component index of \f$ U\f$  
- 2nd index: edge index  
- 3rd index: quadrature node  
  
<a name='BoSSS_Foundation_INonlinInnerEdgeForm_V_NonlinInternalEdge_V(BoSSS_Foundation_EdgeFormParams_ilPSP_MultidimensionalArray___ilPSP_MultidimensionalArray___ilPSP_MultidimensionalArray___ilPSP_MultidimensionalArray___ilPSP_MultidimensionalArray_ilPSP_MultidimensionalArray)_Uout'></a>
`Uout` [ilPSP.MultidimensionalArray](https://docs.microsoft.com/en-us/dotnet/api/ilPSP.MultidimensionalArray 'ilPSP.MultidimensionalArray')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
analog to [Uin](INonlinInnerEdgeForm_V_NonlinInternalEdge_V_kTTYCJPo4+spNcGKwWYO1Q.md#BoSSS_Foundation_INonlinInnerEdgeForm_V_NonlinInternalEdge_V(BoSSS_Foundation_EdgeFormParams_ilPSP_MultidimensionalArray___ilPSP_MultidimensionalArray___ilPSP_MultidimensionalArray___ilPSP_MultidimensionalArray___ilPSP_MultidimensionalArray_ilPSP_MultidimensionalArray)_Uin 'BoSSS.Foundation.INonlinInnerEdgeForm_V.NonlinInternalEdge_V(BoSSS.Foundation.EdgeFormParams, ilPSP.MultidimensionalArray[], ilPSP.MultidimensionalArray[], ilPSP.MultidimensionalArray[], ilPSP.MultidimensionalArray[], ilPSP.MultidimensionalArray, ilPSP.MultidimensionalArray).Uin'), for 'out'-values.<br />
  
<a name='BoSSS_Foundation_INonlinInnerEdgeForm_V_NonlinInternalEdge_V(BoSSS_Foundation_EdgeFormParams_ilPSP_MultidimensionalArray___ilPSP_MultidimensionalArray___ilPSP_MultidimensionalArray___ilPSP_MultidimensionalArray___ilPSP_MultidimensionalArray_ilPSP_MultidimensionalArray)_GradUin'></a>
`GradUin` [ilPSP.MultidimensionalArray](https://docs.microsoft.com/en-us/dotnet/api/ilPSP.MultidimensionalArray 'ilPSP.MultidimensionalArray')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
input: the values of \f$ \nabla U^\mathrm{in}\f$ <br />  
1st index: component index of \f$ U\f$ <br />  
2nd index: edge index<br />  
3rd index: quadrature node<br />  
4th index: spatial direction of derivative<br />
  
<a name='BoSSS_Foundation_INonlinInnerEdgeForm_V_NonlinInternalEdge_V(BoSSS_Foundation_EdgeFormParams_ilPSP_MultidimensionalArray___ilPSP_MultidimensionalArray___ilPSP_MultidimensionalArray___ilPSP_MultidimensionalArray___ilPSP_MultidimensionalArray_ilPSP_MultidimensionalArray)_GradUout'></a>
`GradUout` [ilPSP.MultidimensionalArray](https://docs.microsoft.com/en-us/dotnet/api/ilPSP.MultidimensionalArray 'ilPSP.MultidimensionalArray')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
analog to [GradUin](INonlinInnerEdgeForm_V_NonlinInternalEdge_V_kTTYCJPo4+spNcGKwWYO1Q.md#BoSSS_Foundation_INonlinInnerEdgeForm_V_NonlinInternalEdge_V(BoSSS_Foundation_EdgeFormParams_ilPSP_MultidimensionalArray___ilPSP_MultidimensionalArray___ilPSP_MultidimensionalArray___ilPSP_MultidimensionalArray___ilPSP_MultidimensionalArray_ilPSP_MultidimensionalArray)_GradUin 'BoSSS.Foundation.INonlinInnerEdgeForm_V.NonlinInternalEdge_V(BoSSS.Foundation.EdgeFormParams, ilPSP.MultidimensionalArray[], ilPSP.MultidimensionalArray[], ilPSP.MultidimensionalArray[], ilPSP.MultidimensionalArray[], ilPSP.MultidimensionalArray, ilPSP.MultidimensionalArray).GradUin'), for 'out'-values.  
  
<a name='BoSSS_Foundation_INonlinInnerEdgeForm_V_NonlinInternalEdge_V(BoSSS_Foundation_EdgeFormParams_ilPSP_MultidimensionalArray___ilPSP_MultidimensionalArray___ilPSP_MultidimensionalArray___ilPSP_MultidimensionalArray___ilPSP_MultidimensionalArray_ilPSP_MultidimensionalArray)_fin'></a>
`fin` [ilPSP.MultidimensionalArray](https://docs.microsoft.com/en-us/dotnet/api/ilPSP.MultidimensionalArray 'ilPSP.MultidimensionalArray')  
- output: the values of \f$ {f}^\mathrm{in}(\ldots)\f$ :  
- 1st index: edge index  
- 2nd index: quadrature node  
  
<a name='BoSSS_Foundation_INonlinInnerEdgeForm_V_NonlinInternalEdge_V(BoSSS_Foundation_EdgeFormParams_ilPSP_MultidimensionalArray___ilPSP_MultidimensionalArray___ilPSP_MultidimensionalArray___ilPSP_MultidimensionalArray___ilPSP_MultidimensionalArray_ilPSP_MultidimensionalArray)_fot'></a>
`fot` [ilPSP.MultidimensionalArray](https://docs.microsoft.com/en-us/dotnet/api/ilPSP.MultidimensionalArray 'ilPSP.MultidimensionalArray')  
output: the values of \f$ {f}^\mathrm{out}(\ldots)\f$  
  
