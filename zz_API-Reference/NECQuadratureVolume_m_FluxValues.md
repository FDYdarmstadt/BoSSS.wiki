#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Quadrature.NonLin](BoSSS_Foundation_Quadrature_NonLin.md 'BoSSS.Foundation.Quadrature.NonLin').[NECQuadratureVolume](NECQuadratureVolume.md 'BoSSS.Foundation.Quadrature.NonLin.NECQuadratureVolume')
## NECQuadratureVolume.m_FluxValues Field
values of Riemann flux functions  
```csharp
private MultidimensionalArray[] m_FluxValues;
```
#### Field Value
[ilPSP.MultidimensionalArray](https://docs.microsoft.com/en-us/dotnet/api/ilPSP.MultidimensionalArray 'ilPSP.MultidimensionalArray')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')
### Remarks
index: codomain variable index;  
for each entry:  
<list type="bullet">
  <item>1st index: local cell index, with some offset;</item>
  <item>2nd index: node index;</item>
  <item>3rd index: spatial dimension index;</item>
</list>
