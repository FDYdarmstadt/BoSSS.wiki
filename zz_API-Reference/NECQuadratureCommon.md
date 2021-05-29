#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Quadrature.NonLin](BoSSS_Foundation_Quadrature_NonLin.md 'BoSSS.Foundation.Quadrature.NonLin')
## NECQuadratureCommon Class
Common implementations for edge- and volume-quadrature of   
'N'onlinear 'E'quation 'C'omponents;  
```csharp
internal abstract class NECQuadratureCommon
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; NECQuadratureCommon  

Derived  
&#8627; [NECQuadratureEdge](NECQuadratureEdge.md 'BoSSS.Foundation.Quadrature.NonLin.NECQuadratureEdge')  
&#8627; [NECQuadratureVolume](NECQuadratureVolume.md 'BoSSS.Foundation.Quadrature.NonLin.NECQuadratureVolume')  

| Constructors | |
| :--- | :--- |
| [NECQuadratureCommon(IGridData, SpatialOperator, IList&lt;DGField&gt;, IList&lt;DGField&gt;, UnsetteledCoordinateMapping)](NECQuadratureCommon__ctor_AqVan9ZjfL+kfFAalF57LA.md 'BoSSS.Foundation.Quadrature.NonLin.NECQuadratureCommon.NECQuadratureCommon(BoSSS.Foundation.Grid.IGridData, BoSSS.Foundation.SpatialOperator, System.Collections.Generic.IList&lt;BoSSS.Foundation.DGField&gt;, System.Collections.Generic.IList&lt;BoSSS.Foundation.DGField&gt;, BoSSS.Foundation.UnsetteledCoordinateMapping)') | ctor.<br/> |

| Fields | |
| :--- | :--- |
| [m_alpha](NECQuadratureCommon_m_alpha.md 'BoSSS.Foundation.Quadrature.NonLin.NECQuadratureCommon.m_alpha') | Scaling for the result of the integration, see [m_Output](NECQuadratureCommon_m_Output.md 'BoSSS.Foundation.Quadrature.NonLin.NECQuadratureCommon.m_Output');<br/> |
| [m_CodomainBasisS](NECQuadratureCommon_m_CodomainBasisS.md 'BoSSS.Foundation.Quadrature.NonLin.NECQuadratureCommon.m_CodomainBasisS') | The basis of the codomain variables - these are used as test functions;<br/>equal to the [BasisS](UnsetteledCoordinateMapping_BasisS.md 'BoSSS.Foundation.UnsetteledCoordinateMapping.BasisS')-member<br/>of [m_CodomainMapping](NECQuadratureCommon_m_CodomainMapping.md 'BoSSS.Foundation.Quadrature.NonLin.NECQuadratureCommon.m_CodomainMapping');<br/> |
| [m_CodomainMapping](NECQuadratureCommon_m_CodomainMapping.md 'BoSSS.Foundation.Quadrature.NonLin.NECQuadratureCommon.m_CodomainMapping') | DG coordinate mapping for the codomain (output) of this<br/>quadrature object;<br/>index mapping for [m_Output](NECQuadratureCommon_m_Output.md 'BoSSS.Foundation.Quadrature.NonLin.NECQuadratureCommon.m_Output');<br/> |
| [m_DifferentialOperator](NECQuadratureCommon_m_DifferentialOperator.md 'BoSSS.Foundation.Quadrature.NonLin.NECQuadratureCommon.m_DifferentialOperator') | the differential operator<br/> |
| [m_DomainFields](NECQuadratureCommon_m_DomainFields.md 'BoSSS.Foundation.Quadrature.NonLin.NECQuadratureCommon.m_DomainFields') | domain fields AND parameters (for the evaluation, there is no real difference between a domain field and a parameter)<br/> |
| [m_MyMap](NECQuadratureCommon_m_MyMap.md 'BoSSS.Foundation.Quadrature.NonLin.NECQuadratureCommon.m_MyMap') | Index offset for each codomain variable<br/> |
| [m_NonlinFluxes](NECQuadratureCommon_m_NonlinFluxes.md 'BoSSS.Foundation.Quadrature.NonLin.NECQuadratureCommon.m_NonlinFluxes') | array index: equation index<br/> |
| [m_NonlinFluxesEx](NECQuadratureCommon_m_NonlinFluxesEx.md 'BoSSS.Foundation.Quadrature.NonLin.NECQuadratureCommon.m_NonlinFluxesEx') | array index: equation index<br/> |
| [m_NonlinFluxesExWatches](NECQuadratureCommon_m_NonlinFluxesExWatches.md 'BoSSS.Foundation.Quadrature.NonLin.NECQuadratureCommon.m_NonlinFluxesExWatches') | array index: equation index<br/> |
| [m_NonlinFluxesWatches](NECQuadratureCommon_m_NonlinFluxesWatches.md 'BoSSS.Foundation.Quadrature.NonLin.NECQuadratureCommon.m_NonlinFluxesWatches') | array index: equation index<br/> |
| [m_NoOfTestFunctions](NECQuadratureCommon_m_NoOfTestFunctions.md 'BoSSS.Foundation.Quadrature.NonLin.NECQuadratureCommon.m_NoOfTestFunctions') | Number of test functions;<br/>The test functions are the basis functions of the fields in the codomain;<br/>corresponds with [m_CodomainBasisS](NECQuadratureCommon_m_CodomainBasisS.md 'BoSSS.Foundation.Quadrature.NonLin.NECQuadratureCommon.m_CodomainBasisS');<br/> |
| [m_Output](NECQuadratureCommon_m_Output.md 'BoSSS.Foundation.Quadrature.NonLin.NECQuadratureCommon.m_Output') | output array for the results of the integration;<br/>indices into it should be computed with [m_CodomainMapping](NECQuadratureCommon_m_CodomainMapping.md 'BoSSS.Foundation.Quadrature.NonLin.NECQuadratureCommon.m_CodomainMapping');<br/>The results of the integration/quadrature are multiplied by [m_alpha](NECQuadratureCommon_m_alpha.md 'BoSSS.Foundation.Quadrature.NonLin.NECQuadratureCommon.m_alpha')<br/>and accumulated here;<br/> |
| [m_Quad](NECQuadratureCommon_m_Quad.md 'BoSSS.Foundation.Quadrature.NonLin.NECQuadratureCommon.m_Quad') | The performer of the quadrature.<br/> |
| [m_Time](NECQuadratureCommon_m_Time.md 'BoSSS.Foundation.Quadrature.NonLin.NECQuadratureCommon.m_Time') | [Time](NECQuadratureCommon_Time.md 'BoSSS.Foundation.Quadrature.NonLin.NECQuadratureCommon.Time') |

| Properties | |
| :--- | :--- |
| [GridDat](NECQuadratureCommon_GridDat.md 'BoSSS.Foundation.Quadrature.NonLin.NECQuadratureCommon.GridDat') | the gird on which this quadrature object operates on.<br/> |
| [IsNonEmpty](NECQuadratureCommon_IsNonEmpty.md 'BoSSS.Foundation.Quadrature.NonLin.NECQuadratureCommon.IsNonEmpty') | true, if this integrator is responsible for any component<br/> |
| [Time](NECQuadratureCommon_Time.md 'BoSSS.Foundation.Quadrature.NonLin.NECQuadratureCommon.Time') | time value passed to flux functions<br/> |

| Methods | |
| :--- | :--- |
| [Execute()](NECQuadratureCommon_Execute().md 'BoSSS.Foundation.Quadrature.NonLin.NECQuadratureCommon.Execute()') | executes the quadrature<br/> |
