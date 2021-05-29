#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation](BoSSS_Foundation.md 'BoSSS.Foundation').[SpatialOperator](SpatialOperator.md 'BoSSS.Foundation.SpatialOperator')
## SpatialOperator.EvaluatorNonLin Class
evaluation of operators  
```csharp
protected class SpatialOperator.EvaluatorNonLin : BoSSS.Foundation.SpatialOperator.EvaluatorBase,
BoSSS.Foundation.IEvaluatorNonLin,
BoSSS.Foundation.IEvaluator
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; [EvaluatorBase](SpatialOperator_EvaluatorBase.md 'BoSSS.Foundation.SpatialOperator.EvaluatorBase') &#129106; EvaluatorNonLin  

Implements [IEvaluatorNonLin](IEvaluatorNonLin.md 'BoSSS.Foundation.IEvaluatorNonLin'), [IEvaluator](IEvaluator.md 'BoSSS.Foundation.IEvaluator')  

| Constructors | |
| :--- | :--- |
| [EvaluatorNonLin(SpatialOperator, IList&lt;DGField&gt;, IList&lt;DGField&gt;, UnsetteledCoordinateMapping, ICompositeQuadRule&lt;QuadRule&gt;, ICompositeQuadRule&lt;QuadRule&gt;)](SpatialOperator_EvaluatorNonLin__ctor_2wkNN9Er9Mbs1E4vs3DdFQ.md 'BoSSS.Foundation.SpatialOperator.EvaluatorNonLin.EvaluatorNonLin(BoSSS.Foundation.SpatialOperator, System.Collections.Generic.IList&lt;BoSSS.Foundation.DGField&gt;, System.Collections.Generic.IList&lt;BoSSS.Foundation.DGField&gt;, BoSSS.Foundation.UnsetteledCoordinateMapping, BoSSS.Foundation.Quadrature.ICompositeQuadRule&lt;BoSSS.Foundation.Quadrature.QuadRule&gt;, BoSSS.Foundation.Quadrature.ICompositeQuadRule&lt;BoSSS.Foundation.Quadrature.QuadRule&gt;)') | Not for direct user interaction<br/> |

| Fields | |
| :--- | :--- |
| [m_ComplicatedPeriodicEdge](SpatialOperator_EvaluatorNonLin_m_ComplicatedPeriodicEdge.md 'BoSSS.Foundation.SpatialOperator.EvaluatorNonLin.m_ComplicatedPeriodicEdge') | If the grid contains some periodic boundaries which are not parallel (e.g. some cake-pie-subsection of a rotational domain)<br/>periodicity required additional transformations/rotations of vectors for **both** sides of the periodic edge;<br/>Furthermore, these rotations are different (inverse) for the in- and the out-edge, <br/>therefore the contribution to the out-cell is computed in a second pass, by this integrator.<br/> |
| [m_NonlinearEdge](SpatialOperator_EvaluatorNonLin_m_NonlinearEdge.md 'BoSSS.Foundation.SpatialOperator.EvaluatorNonLin.m_NonlinearEdge') | if the right-hand-side is present and contains nonlinear components, <br/>this is the corresponding edge quadrature;<br/>otherwise, this member is null;<br/> |
| [m_NonlinearVolume](SpatialOperator_EvaluatorNonLin_m_NonlinearVolume.md 'BoSSS.Foundation.SpatialOperator.EvaluatorNonLin.m_NonlinearVolume') | if the right-hand-side is present and contains nonlinear components, <br/>this is the corresponding volume quadrature;<br/>otherwise, this member is null;<br/> |

| Properties | |
| :--- | :--- |
| [DomainFields](SpatialOperator_EvaluatorNonLin_DomainFields.md 'BoSSS.Foundation.SpatialOperator.EvaluatorNonLin.DomainFields') | DG fields which serve a input for the spatial operator.<br/> |

| Methods | |
| :--- | :--- |
| [Evaluate&lt;Tout&gt;(double, double, Tout, double[])](SpatialOperator_EvaluatorNonLin_Evaluate_GmW+2eLuJ1iEXPucGPk09Q.md 'BoSSS.Foundation.SpatialOperator.EvaluatorNonLin.Evaluate&lt;Tout&gt;(double, double, Tout, double[])') | evaluates the differential operator ([Owner](https://docs.microsoft.com/en-us/dotnet/api/Owner 'Owner'))<br/>for the domain variables/fields in [DomainMapping](https://docs.microsoft.com/en-us/dotnet/api/DomainMapping 'DomainMapping'), i.e.<br/>performs the operation<br/>[output](SpatialOperator_EvaluatorNonLin_Evaluate_GmW+2eLuJ1iEXPucGPk09Q.md#BoSSS_Foundation_SpatialOperator_EvaluatorNonLin_Evaluate_Tout_(double_double_Tout_double__)_output 'BoSSS.Foundation.SpatialOperator.EvaluatorNonLin.Evaluate&lt;Tout&gt;(double, double, Tout, double[]).output') = [output](SpatialOperator_EvaluatorNonLin_Evaluate_GmW+2eLuJ1iEXPucGPk09Q.md#BoSSS_Foundation_SpatialOperator_EvaluatorNonLin_Evaluate_Tout_(double_double_Tout_double__)_output 'BoSSS.Foundation.SpatialOperator.EvaluatorNonLin.Evaluate&lt;Tout&gt;(double, double, Tout, double[]).output')*[beta](SpatialOperator_EvaluatorNonLin_Evaluate_GmW+2eLuJ1iEXPucGPk09Q.md#BoSSS_Foundation_SpatialOperator_EvaluatorNonLin_Evaluate_Tout_(double_double_Tout_double__)_beta 'BoSSS.Foundation.SpatialOperator.EvaluatorNonLin.Evaluate&lt;Tout&gt;(double, double, Tout, double[]).beta') + Op(%)*[alpha](SpatialOperator_EvaluatorNonLin_Evaluate_GmW+2eLuJ1iEXPucGPk09Q.md#BoSSS_Foundation_SpatialOperator_EvaluatorNonLin_Evaluate_Tout_(double_double_Tout_double__)_alpha 'BoSSS.Foundation.SpatialOperator.EvaluatorNonLin.Evaluate&lt;Tout&gt;(double, double, Tout, double[]).alpha') |
| [GetTrxFields()](SpatialOperator_EvaluatorNonLin_GetTrxFields().md 'BoSSS.Foundation.SpatialOperator.EvaluatorNonLin.GetTrxFields()') | Returns domain fields and parameters.<br/> |
| [RestrictQr(ICompositeQuadRule&lt;QuadRule&gt;, EdgeMask)](SpatialOperator_EvaluatorNonLin_RestrictQr_2GSJAYf2QvUQdWyu8gyHyw.md 'BoSSS.Foundation.SpatialOperator.EvaluatorNonLin.RestrictQr(BoSSS.Foundation.Quadrature.ICompositeQuadRule&lt;BoSSS.Foundation.Quadrature.QuadRule&gt;, BoSSS.Foundation.Grid.EdgeMask)') | Removes all edes from a quadrature rule [Qr](SpatialOperator_EvaluatorNonLin_RestrictQr_2GSJAYf2QvUQdWyu8gyHyw.md#BoSSS_Foundation_SpatialOperator_EvaluatorNonLin_RestrictQr(BoSSS_Foundation_Quadrature_ICompositeQuadRule_BoSSS_Foundation_Quadrature_QuadRule__BoSSS_Foundation_Grid_EdgeMask)_Qr 'BoSSS.Foundation.SpatialOperator.EvaluatorNonLin.RestrictQr(BoSSS.Foundation.Quadrature.ICompositeQuadRule&lt;BoSSS.Foundation.Quadrature.QuadRule&gt;, BoSSS.Foundation.Grid.EdgeMask).Qr') which are not contained in the mask [Restriction](SpatialOperator_EvaluatorNonLin_RestrictQr_2GSJAYf2QvUQdWyu8gyHyw.md#BoSSS_Foundation_SpatialOperator_EvaluatorNonLin_RestrictQr(BoSSS_Foundation_Quadrature_ICompositeQuadRule_BoSSS_Foundation_Quadrature_QuadRule__BoSSS_Foundation_Grid_EdgeMask)_Restriction 'BoSSS.Foundation.SpatialOperator.EvaluatorNonLin.RestrictQr(BoSSS.Foundation.Quadrature.ICompositeQuadRule&lt;BoSSS.Foundation.Quadrature.QuadRule&gt;, BoSSS.Foundation.Grid.EdgeMask).Restriction') |
