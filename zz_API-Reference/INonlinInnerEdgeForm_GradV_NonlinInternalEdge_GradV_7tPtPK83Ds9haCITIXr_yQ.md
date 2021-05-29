#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation](BoSSS_Foundation.md 'BoSSS.Foundation').[INonlinInnerEdgeForm_GradV](INonlinInnerEdgeForm_GradV.md 'BoSSS.Foundation.INonlinInnerEdgeForm_GradV')
## INonlinInnerEdgeForm_GradV.NonlinInternalEdge_GradV(EdgeFormParams, MultidimensionalArray[], MultidimensionalArray[], MultidimensionalArray[], MultidimensionalArray[], MultidimensionalArray, MultidimensionalArray) Method
the values of \f$ \vec{f}^{*}(\ldots)\f$   on interior edges on \f$ \Gamma_{\mathrm{int}}\f$ .  
```csharp
void NonlinInternalEdge_GradV(ref BoSSS.Foundation.EdgeFormParams efp, ilPSP.MultidimensionalArray[] Uin, ilPSP.MultidimensionalArray[] Uout, ilPSP.MultidimensionalArray[] GradUin, ilPSP.MultidimensionalArray[] GradUout, ilPSP.MultidimensionalArray fIN, ilPSP.MultidimensionalArray fOT);
```
#### Parameters
<a name='BoSSS_Foundation_INonlinInnerEdgeForm_GradV_NonlinInternalEdge_GradV(BoSSS_Foundation_EdgeFormParams_ilPSP_MultidimensionalArray___ilPSP_MultidimensionalArray___ilPSP_MultidimensionalArray___ilPSP_MultidimensionalArray___ilPSP_MultidimensionalArray_ilPSP_MultidimensionalArray)_efp'></a>
`efp` [EdgeFormParams](EdgeFormParams.md 'BoSSS.Foundation.EdgeFormParams')  
  
<a name='BoSSS_Foundation_INonlinInnerEdgeForm_GradV_NonlinInternalEdge_GradV(BoSSS_Foundation_EdgeFormParams_ilPSP_MultidimensionalArray___ilPSP_MultidimensionalArray___ilPSP_MultidimensionalArray___ilPSP_MultidimensionalArray___ilPSP_MultidimensionalArray_ilPSP_MultidimensionalArray)_Uin'></a>
`Uin` [ilPSP.MultidimensionalArray](https://docs.microsoft.com/en-us/dotnet/api/ilPSP.MultidimensionalArray 'ilPSP.MultidimensionalArray')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
input: the values of \f$ U^\mathrm{in}\f$ <br />  
1st index: component index of \f$ U\f$ <br />  
2nd index: edge index<br />  
3rd index: quadrature node<br />
  
<a name='BoSSS_Foundation_INonlinInnerEdgeForm_GradV_NonlinInternalEdge_GradV(BoSSS_Foundation_EdgeFormParams_ilPSP_MultidimensionalArray___ilPSP_MultidimensionalArray___ilPSP_MultidimensionalArray___ilPSP_MultidimensionalArray___ilPSP_MultidimensionalArray_ilPSP_MultidimensionalArray)_Uout'></a>
`Uout` [ilPSP.MultidimensionalArray](https://docs.microsoft.com/en-us/dotnet/api/ilPSP.MultidimensionalArray 'ilPSP.MultidimensionalArray')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
analog to [Uin](INonlinInnerEdgeForm_GradV_NonlinInternalEdge_GradV_7tPtPK83Ds9haCITIXr_yQ.md#BoSSS_Foundation_INonlinInnerEdgeForm_GradV_NonlinInternalEdge_GradV(BoSSS_Foundation_EdgeFormParams_ilPSP_MultidimensionalArray___ilPSP_MultidimensionalArray___ilPSP_MultidimensionalArray___ilPSP_MultidimensionalArray___ilPSP_MultidimensionalArray_ilPSP_MultidimensionalArray)_Uin 'BoSSS.Foundation.INonlinInnerEdgeForm_GradV.NonlinInternalEdge_GradV(BoSSS.Foundation.EdgeFormParams, ilPSP.MultidimensionalArray[], ilPSP.MultidimensionalArray[], ilPSP.MultidimensionalArray[], ilPSP.MultidimensionalArray[], ilPSP.MultidimensionalArray, ilPSP.MultidimensionalArray).Uin'), for 'out'-values.<br />
  
<a name='BoSSS_Foundation_INonlinInnerEdgeForm_GradV_NonlinInternalEdge_GradV(BoSSS_Foundation_EdgeFormParams_ilPSP_MultidimensionalArray___ilPSP_MultidimensionalArray___ilPSP_MultidimensionalArray___ilPSP_MultidimensionalArray___ilPSP_MultidimensionalArray_ilPSP_MultidimensionalArray)_GradUin'></a>
`GradUin` [ilPSP.MultidimensionalArray](https://docs.microsoft.com/en-us/dotnet/api/ilPSP.MultidimensionalArray 'ilPSP.MultidimensionalArray')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
input: the values of \f$ \nabla U^\mathrm{in}\f$ <br />  
1st index: component index of \f$ U\f$ <br />  
2nd index: edge index<br />  
3rd index: quadrature node<br />  
4th index: spatial direction of derivative<br />
  
<a name='BoSSS_Foundation_INonlinInnerEdgeForm_GradV_NonlinInternalEdge_GradV(BoSSS_Foundation_EdgeFormParams_ilPSP_MultidimensionalArray___ilPSP_MultidimensionalArray___ilPSP_MultidimensionalArray___ilPSP_MultidimensionalArray___ilPSP_MultidimensionalArray_ilPSP_MultidimensionalArray)_GradUout'></a>
`GradUout` [ilPSP.MultidimensionalArray](https://docs.microsoft.com/en-us/dotnet/api/ilPSP.MultidimensionalArray 'ilPSP.MultidimensionalArray')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
analog to [GradUin](INonlinInnerEdgeForm_GradV_NonlinInternalEdge_GradV_7tPtPK83Ds9haCITIXr_yQ.md#BoSSS_Foundation_INonlinInnerEdgeForm_GradV_NonlinInternalEdge_GradV(BoSSS_Foundation_EdgeFormParams_ilPSP_MultidimensionalArray___ilPSP_MultidimensionalArray___ilPSP_MultidimensionalArray___ilPSP_MultidimensionalArray___ilPSP_MultidimensionalArray_ilPSP_MultidimensionalArray)_GradUin 'BoSSS.Foundation.INonlinInnerEdgeForm_GradV.NonlinInternalEdge_GradV(BoSSS.Foundation.EdgeFormParams, ilPSP.MultidimensionalArray[], ilPSP.MultidimensionalArray[], ilPSP.MultidimensionalArray[], ilPSP.MultidimensionalArray[], ilPSP.MultidimensionalArray, ilPSP.MultidimensionalArray).GradUin'), for 'out'-values.  
  
<a name='BoSSS_Foundation_INonlinInnerEdgeForm_GradV_NonlinInternalEdge_GradV(BoSSS_Foundation_EdgeFormParams_ilPSP_MultidimensionalArray___ilPSP_MultidimensionalArray___ilPSP_MultidimensionalArray___ilPSP_MultidimensionalArray___ilPSP_MultidimensionalArray_ilPSP_MultidimensionalArray)_fIN'></a>
`fIN` [ilPSP.MultidimensionalArray](https://docs.microsoft.com/en-us/dotnet/api/ilPSP.MultidimensionalArray 'ilPSP.MultidimensionalArray')  
output: the values of \f$ {f}^\mathrm{in}(\ldots)\f$ :<br />  
1st index: edge index<br />  
2nd index: quadrature node<br />  
3rd index: component index of  \f$ \vec{f}^\mathrm{in}(\ldots)\f$ . <br />
  
<a name='BoSSS_Foundation_INonlinInnerEdgeForm_GradV_NonlinInternalEdge_GradV(BoSSS_Foundation_EdgeFormParams_ilPSP_MultidimensionalArray___ilPSP_MultidimensionalArray___ilPSP_MultidimensionalArray___ilPSP_MultidimensionalArray___ilPSP_MultidimensionalArray_ilPSP_MultidimensionalArray)_fOT'></a>
`fOT` [ilPSP.MultidimensionalArray](https://docs.microsoft.com/en-us/dotnet/api/ilPSP.MultidimensionalArray 'ilPSP.MultidimensionalArray')  
like [fIN](INonlinInnerEdgeForm_GradV_NonlinInternalEdge_GradV_7tPtPK83Ds9haCITIXr_yQ.md#BoSSS_Foundation_INonlinInnerEdgeForm_GradV_NonlinInternalEdge_GradV(BoSSS_Foundation_EdgeFormParams_ilPSP_MultidimensionalArray___ilPSP_MultidimensionalArray___ilPSP_MultidimensionalArray___ilPSP_MultidimensionalArray___ilPSP_MultidimensionalArray_ilPSP_MultidimensionalArray)_fIN 'BoSSS.Foundation.INonlinInnerEdgeForm_GradV.NonlinInternalEdge_GradV(BoSSS.Foundation.EdgeFormParams, ilPSP.MultidimensionalArray[], ilPSP.MultidimensionalArray[], ilPSP.MultidimensionalArray[], ilPSP.MultidimensionalArray[], ilPSP.MultidimensionalArray, ilPSP.MultidimensionalArray).fIN'), for OUT-cells.  
  
