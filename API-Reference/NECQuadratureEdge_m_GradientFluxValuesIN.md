#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Quadrature.NonLin](BoSSS_Foundation_Quadrature_NonLin.md 'BoSSS.Foundation.Quadrature.NonLin').[NECQuadratureEdge](NECQuadratureEdge.md 'BoSSS.Foundation.Quadrature.NonLin.NECQuadratureEdge')
## NECQuadratureEdge.m_GradientFluxValuesIN Field
values of 'Gradient fluxes' at quadrature nodes, for the IN-cell (in order to support arbitrary forms, IN and OUT flux may differ)  
```csharp
private MultidimensionalArray[] m_GradientFluxValuesIN;
```
#### Field Value
[ilPSP.MultidimensionalArray](https://docs.microsoft.com/en-us/dotnet/api/ilPSP.MultidimensionalArray 'ilPSP.MultidimensionalArray')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')
### Remarks
Array index: codomain variable index: (see   
[CodomainVar](SpatialOperator_CodomainVar.md 'BoSSS.Foundation.SpatialOperator.CodomainVar'),  
[m_DifferentialOperator](NECQuadratureCommon_m_DifferentialOperator.md 'BoSSS.Foundation.Quadrature.NonLin.NECQuadratureCommon.m_DifferentialOperator'));  
<br />  
For each [ilPSP.MultidimensionalArray](https://docs.microsoft.com/en-us/dotnet/api/ilPSP.MultidimensionalArray 'ilPSP.MultidimensionalArray'):  
<list type="bullet">
  <item>1st index/array index: codomain variable index</item>
  <item>2nd index: local edge index, with some offset;</item>
  <item>3rd index: node index;</item>
  <item>4th index: spatial direction;</item>
</list>
