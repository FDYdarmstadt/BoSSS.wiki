#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Quadrature.NonLin](BoSSS_Foundation_Quadrature_NonLin.md 'BoSSS.Foundation.Quadrature.NonLin')
## NECQuadratureVolume Class
edge quadrature of nonlinear equation components  
```csharp
internal class NECQuadratureVolume : BoSSS.Foundation.Quadrature.NonLin.NECQuadratureCommon
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; [NECQuadratureCommon](NECQuadratureCommon.md 'BoSSS.Foundation.Quadrature.NonLin.NECQuadratureCommon') &#129106; NECQuadratureVolume  

| Constructors | |
| :--- | :--- |
| [NECQuadratureVolume(IGridData, SpatialOperator, IList&lt;DGField&gt;, IList&lt;DGField&gt;, UnsetteledCoordinateMapping, ICompositeQuadRule&lt;QuadRule&gt;)](NECQuadratureVolume__ctor_hugU_dfEV7ymjwtmR_ZunA.md 'BoSSS.Foundation.Quadrature.NonLin.NECQuadratureVolume.NECQuadratureVolume(BoSSS.Foundation.Grid.IGridData, BoSSS.Foundation.SpatialOperator, System.Collections.Generic.IList&lt;BoSSS.Foundation.DGField&gt;, System.Collections.Generic.IList&lt;BoSSS.Foundation.DGField&gt;, BoSSS.Foundation.UnsetteledCoordinateMapping, BoSSS.Foundation.Quadrature.ICompositeQuadRule&lt;BoSSS.Foundation.Quadrature.QuadRule&gt;)') | ctor.<br/> |

| Fields | |
| :--- | :--- |
| [m_FieldGradients](NECQuadratureVolume_m_FieldGradients.md 'BoSSS.Foundation.Quadrature.NonLin.NECQuadratureVolume.m_FieldGradients') | values of fields in the domain (of the operator);<br/> |
| [m_FieldValues](NECQuadratureVolume_m_FieldValues.md 'BoSSS.Foundation.Quadrature.NonLin.NECQuadratureVolume.m_FieldValues') | values of fields in the domain (of the operator);<br/> |
| [m_FluxValues](NECQuadratureVolume_m_FluxValues.md 'BoSSS.Foundation.Quadrature.NonLin.NECQuadratureVolume.m_FluxValues') | values of Riemann flux functions<br/> |
| [m_FluxValuesTrf](NECQuadratureVolume_m_FluxValuesTrf.md 'BoSSS.Foundation.Quadrature.NonLin.NECQuadratureVolume.m_FluxValuesTrf') | values of Riemann flux functions, transformed to reference coordinate system.<br/> |
| [m_GradientRequired](NECQuadratureVolume_m_GradientRequired.md 'BoSSS.Foundation.Quadrature.NonLin.NECQuadratureVolume.m_GradientRequired') | true, if the evaluation of the gradient of a domain variable is required. <br/>index: correlates with domain variables<br/> |
| [m_MaxCodBasis](NECQuadratureVolume_m_MaxCodBasis.md 'BoSSS.Foundation.Quadrature.NonLin.NECQuadratureVolume.m_MaxCodBasis') | Maximal codomain/testfunction basis for which the values are required.<br/> |
| [m_MaxCodBasis_Gradient](NECQuadratureVolume_m_MaxCodBasis_Gradient.md 'BoSSS.Foundation.Quadrature.NonLin.NECQuadratureVolume.m_MaxCodBasis_Gradient') | Maximal codomain/testfunction basis for which the gradient values are required.<br/> |
| [m_NonlinFormGradV](NECQuadratureVolume_m_NonlinFormGradV.md 'BoSSS.Foundation.Quadrature.NonLin.NECQuadratureVolume.m_NonlinFormGradV') | array index: equation index/codomain variable index<br/> |
| [m_NonlinFormV](NECQuadratureVolume_m_NonlinFormV.md 'BoSSS.Foundation.Quadrature.NonLin.NECQuadratureVolume.m_NonlinFormV') | array index: equation index/codomain variable index<br/> |
| [m_NonlinSources](NECQuadratureVolume_m_NonlinSources.md 'BoSSS.Foundation.Quadrature.NonLin.NECQuadratureVolume.m_NonlinSources') | array index: equation index/codomain variable index<br/> |
| [m_SourceValues](NECQuadratureVolume_m_SourceValues.md 'BoSSS.Foundation.Quadrature.NonLin.NECQuadratureVolume.m_SourceValues') | index: equation;<br/>an entry is null, if the corresponding equation contains no sources <br/>([m_NonlinSources](NECQuadratureVolume_m_NonlinSources.md 'BoSSS.Foundation.Quadrature.NonLin.NECQuadratureVolume.m_NonlinSources'));<br/>for each entry:<br/>1st index: local edge index, with some offset;<br/>2nd index: node index;<br/> |
| [m_TestFuncGradWeighted](NECQuadratureVolume_m_TestFuncGradWeighted.md 'BoSSS.Foundation.Quadrature.NonLin.NECQuadratureVolume.m_TestFuncGradWeighted') | Buffer to store values of test function gradients multiplied by quadrature weights.<br/> |
| [m_TestFuncWeighted](NECQuadratureVolume_m_TestFuncWeighted.md 'BoSSS.Foundation.Quadrature.NonLin.NECQuadratureVolume.m_TestFuncWeighted') | Buffer to store values of test functions multiplied by quadrature weights.<br/> |
| [m_ValueRequired](NECQuadratureVolume_m_ValueRequired.md 'BoSSS.Foundation.Quadrature.NonLin.NECQuadratureVolume.m_ValueRequired') | true, if the evaluation of the a domain variable is required. <br/>index: correlates with domain variables<br/> |

| Properties | |
| :--- | :--- |
| [IsNonEmpty](NECQuadratureVolume_IsNonEmpty.md 'BoSSS.Foundation.Quadrature.NonLin.NECQuadratureVolume.IsNonEmpty') | true, if this integrator is responsible for any component<br/> |

| Methods | |
| :--- | :--- |
| [EvaluateEx(int, int, QuadRule, MultidimensionalArray)](NECQuadratureVolume_EvaluateEx_7gcUExg5rD5TSDVl+fn3Iw.md 'BoSSS.Foundation.Quadrature.NonLin.NECQuadratureVolume.EvaluateEx(int, int, BoSSS.Foundation.Quadrature.QuadRule, ilPSP.MultidimensionalArray)') |  |
| [SaveIntegrationResults(int, int, MultidimensionalArray)](NECQuadratureVolume_SaveIntegrationResults_PyW_SP6PEBHbO6fNIKyJEw.md 'BoSSS.Foundation.Quadrature.NonLin.NECQuadratureVolume.SaveIntegrationResults(int, int, ilPSP.MultidimensionalArray)') |  |
