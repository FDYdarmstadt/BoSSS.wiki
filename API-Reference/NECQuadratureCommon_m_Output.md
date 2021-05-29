#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Quadrature.NonLin](BoSSS_Foundation_Quadrature_NonLin.md 'BoSSS.Foundation.Quadrature.NonLin').[NECQuadratureCommon](NECQuadratureCommon.md 'BoSSS.Foundation.Quadrature.NonLin.NECQuadratureCommon')
## NECQuadratureCommon.m_Output Field
output array for the results of the integration;  
indices into it should be computed with [m_CodomainMapping](NECQuadratureCommon_m_CodomainMapping.md 'BoSSS.Foundation.Quadrature.NonLin.NECQuadratureCommon.m_CodomainMapping');  
The results of the integration/quadrature are multiplied by [m_alpha](NECQuadratureCommon_m_alpha.md 'BoSSS.Foundation.Quadrature.NonLin.NECQuadratureCommon.m_alpha')  
and accumulated here;  
```csharp
public IList<double> m_Output;
```
#### Field Value
[System.Collections.Generic.IList&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IList-1 'System.Collections.Generic.IList`1')[System.Double](https://docs.microsoft.com/en-us/dotnet/api/System.Double 'System.Double')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IList-1 'System.Collections.Generic.IList`1')
