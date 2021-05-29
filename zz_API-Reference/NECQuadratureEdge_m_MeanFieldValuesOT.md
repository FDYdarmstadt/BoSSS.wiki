#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Quadrature.NonLin](BoSSS_Foundation_Quadrature_NonLin.md 'BoSSS.Foundation.Quadrature.NonLin').[NECQuadratureEdge](NECQuadratureEdge.md 'BoSSS.Foundation.Quadrature.NonLin.NECQuadratureEdge')
## NECQuadratureEdge.m_MeanFieldValuesOT Field
storage for mean field values at quadrature nodes in the second cell which bounds to the edge;  
array index: field index, where field order is defined by [m_DomainFields](NECQuadratureCommon_m_DomainFields.md 'BoSSS.Foundation.Quadrature.NonLin.NECQuadratureCommon.m_DomainFields')  
if one array entry is null, no mean value evaluation of the corresponding field is needed,  
because there is no [INonlinearFluxEx](INonlinearFluxEx.md 'BoSSS.Foundation.INonlinearFluxEx')-object which requires it.  
1st index: local edge index, with some offset;  
of course, the mean value is equal on all quadrature nodes on an edge, so there is no index   
for the quadrature node;  
```csharp
private MultidimensionalArray[] m_MeanFieldValuesOT;
```
#### Field Value
[ilPSP.MultidimensionalArray](https://docs.microsoft.com/en-us/dotnet/api/ilPSP.MultidimensionalArray 'ilPSP.MultidimensionalArray')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')
