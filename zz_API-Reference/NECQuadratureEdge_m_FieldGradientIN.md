#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Quadrature.NonLin](BoSSS_Foundation_Quadrature_NonLin.md 'BoSSS.Foundation.Quadrature.NonLin').[NECQuadratureEdge](NECQuadratureEdge.md 'BoSSS.Foundation.Quadrature.NonLin.NECQuadratureEdge')
## NECQuadratureEdge.m_FieldGradientIN Field
storage for field gradients at quadrature nodes in the first (in) cell which bounds to the edge;  
```csharp
private MultidimensionalArray[] m_FieldGradientIN;
```
#### Field Value
[ilPSP.MultidimensionalArray](https://docs.microsoft.com/en-us/dotnet/api/ilPSP.MultidimensionalArray 'ilPSP.MultidimensionalArray')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')
### Remarks
array index: field index, where field order is defined by [m_DomainFields](NECQuadratureCommon_m_DomainFields.md 'BoSSS.Foundation.Quadrature.NonLin.NECQuadratureCommon.m_DomainFields');  
<br />  
For each [ilPSP.MultidimensionalArray](https://docs.microsoft.com/en-us/dotnet/api/ilPSP.MultidimensionalArray 'ilPSP.MultidimensionalArray'):  
<list type="bullet">
  <item>1st index: local edge index, with some offset;</item>
  <item>2nd index: node index;</item>
  <item>3rd index: spatial direction of derivative</item>
</list>
