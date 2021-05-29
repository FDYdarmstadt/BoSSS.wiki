#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Quadrature.NonLin](BoSSS_Foundation_Quadrature_NonLin.md 'BoSSS.Foundation.Quadrature.NonLin').[NECQuadratureVolume](NECQuadratureVolume.md 'BoSSS.Foundation.Quadrature.NonLin.NECQuadratureVolume')
## NECQuadratureVolume.m_SourceValues Field
index: equation;  
an entry is null, if the corresponding equation contains no sources   
([m_NonlinSources](NECQuadratureVolume_m_NonlinSources.md 'BoSSS.Foundation.Quadrature.NonLin.NECQuadratureVolume.m_NonlinSources'));  
for each entry:  
1st index: local edge index, with some offset;  
2nd index: node index;  
```csharp
private MultidimensionalArray[] m_SourceValues;
```
#### Field Value
[ilPSP.MultidimensionalArray](https://docs.microsoft.com/en-us/dotnet/api/ilPSP.MultidimensionalArray 'ilPSP.MultidimensionalArray')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')
