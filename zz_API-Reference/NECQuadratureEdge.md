#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Quadrature.NonLin](BoSSS_Foundation_Quadrature_NonLin.md 'BoSSS.Foundation.Quadrature.NonLin')
## NECQuadratureEdge Class
edge quadrature of nonlinear equation components  
```csharp
internal class NECQuadratureEdge : BoSSS.Foundation.Quadrature.NonLin.NECQuadratureCommon
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; [NECQuadratureCommon](NECQuadratureCommon.md 'BoSSS.Foundation.Quadrature.NonLin.NECQuadratureCommon') &#129106; NECQuadratureEdge  

| Constructors | |
| :--- | :--- |
| [NECQuadratureEdge(IGridData, SpatialOperator, IList&lt;DGField&gt;, IList&lt;DGField&gt;, UnsetteledCoordinateMapping, ICompositeQuadRule&lt;QuadRule&gt;)](NECQuadratureEdge__ctor_aeS5cAk9gqZ+BsPVz18UHg.md 'BoSSS.Foundation.Quadrature.NonLin.NECQuadratureEdge.NECQuadratureEdge(BoSSS.Foundation.Grid.IGridData, BoSSS.Foundation.SpatialOperator, System.Collections.Generic.IList&lt;BoSSS.Foundation.DGField&gt;, System.Collections.Generic.IList&lt;BoSSS.Foundation.DGField&gt;, BoSSS.Foundation.UnsetteledCoordinateMapping, BoSSS.Foundation.Quadrature.ICompositeQuadRule&lt;BoSSS.Foundation.Quadrature.QuadRule&gt;)') | ctor.<br/> |

| Fields | |
| :--- | :--- |
| [_PeriodicVectorTrafo](NECQuadratureEdge__PeriodicVectorTrafo.md 'BoSSS.Foundation.Quadrature.NonLin.NECQuadratureEdge._PeriodicVectorTrafo') | [PeriodicVectorTrafo](NECQuadratureEdge_PeriodicVectorTrafo.md 'BoSSS.Foundation.Quadrature.NonLin.NECQuadratureEdge.PeriodicVectorTrafo') |
| [m_EdgeForm_GradV](NECQuadratureEdge_m_EdgeForm_GradV.md 'BoSSS.Foundation.Quadrature.NonLin.NECQuadratureEdge.m_EdgeForm_GradV') | array index: codomain variable<br/> |
| [m_EdgeForm_V](NECQuadratureEdge_m_EdgeForm_V.md 'BoSSS.Foundation.Quadrature.NonLin.NECQuadratureEdge.m_EdgeForm_V') | array index: codomain variable<br/> |
| [m_FieldGradientIN](NECQuadratureEdge_m_FieldGradientIN.md 'BoSSS.Foundation.Quadrature.NonLin.NECQuadratureEdge.m_FieldGradientIN') | storage for field gradients at quadrature nodes in the first (in) cell which bounds to the edge;<br/> |
| [m_FieldGradientOT](NECQuadratureEdge_m_FieldGradientOT.md 'BoSSS.Foundation.Quadrature.NonLin.NECQuadratureEdge.m_FieldGradientOT') | storage for field gradients at quadrature nodes in the second (out) cell which bounds to the edge;<br/> |
| [m_FieldValuesIN](NECQuadratureEdge_m_FieldValuesIN.md 'BoSSS.Foundation.Quadrature.NonLin.NECQuadratureEdge.m_FieldValuesIN') | storage for field values at quadrature nodes in the first (in) cell which bounds to the edge;<br/> |
| [m_FieldValuesOT](NECQuadratureEdge_m_FieldValuesOT.md 'BoSSS.Foundation.Quadrature.NonLin.NECQuadratureEdge.m_FieldValuesOT') | storage for field values at quadrature nodes in the second (out) cell which bounds to the edge;<br/> |
| [m_FluxValuesIN](NECQuadratureEdge_m_FluxValuesIN.md 'BoSSS.Foundation.Quadrature.NonLin.NECQuadratureEdge.m_FluxValuesIN') | values of Riemann fluxes at quadrature nodes, for the IN-cell (in order to support arbitrary forms, IN and OUT flux may differ)<br/> |
| [m_FluxValuesOT](NECQuadratureEdge_m_FluxValuesOT.md 'BoSSS.Foundation.Quadrature.NonLin.NECQuadratureEdge.m_FluxValuesOT') | values of Riemann fluxes at quadrature nodes, for the IN-cell (in order to support arbitrary forms, IN and OUT flux may differ)<br/> |
| [m_GradientFluxValuesIN](NECQuadratureEdge_m_GradientFluxValuesIN.md 'BoSSS.Foundation.Quadrature.NonLin.NECQuadratureEdge.m_GradientFluxValuesIN') | values of 'Gradient fluxes' at quadrature nodes, for the IN-cell (in order to support arbitrary forms, IN and OUT flux may differ)<br/> |
| [m_GradientFluxValuesOT](NECQuadratureEdge_m_GradientFluxValuesOT.md 'BoSSS.Foundation.Quadrature.NonLin.NECQuadratureEdge.m_GradientFluxValuesOT') | values of 'Gradient fluxes' at quadrature nodes, for the IN-cell (in order to support arbitary forms, IN and OUT flux may differ)<br/> |
| [m_MeanFieldValuesIN](NECQuadratureEdge_m_MeanFieldValuesIN.md 'BoSSS.Foundation.Quadrature.NonLin.NECQuadratureEdge.m_MeanFieldValuesIN') | storage for mean field values at quadrature nodes in the second cell which bounds to the edge;<br/>array index: field index, where field order is defined by [m_DomainFields](NECQuadratureCommon_m_DomainFields.md 'BoSSS.Foundation.Quadrature.NonLin.NECQuadratureCommon.m_DomainFields')<br/>if one array entry is null, no mean value evaluation of the corresponding field is needed,<br/>because ther is no [INonlinearFluxEx](INonlinearFluxEx.md 'BoSSS.Foundation.INonlinearFluxEx')-object which requires it.<br/>1st index: local edge index, with some offset;<br/>of course, the mean value is equal on all quadrature nodes on an edge, so there is no index <br/>for the quadrature node;<br/> |
| [m_MeanFieldValuesOT](NECQuadratureEdge_m_MeanFieldValuesOT.md 'BoSSS.Foundation.Quadrature.NonLin.NECQuadratureEdge.m_MeanFieldValuesOT') | storage for mean field values at quadrature nodes in the second cell which bounds to the edge;<br/>array index: field index, where field order is defined by [m_DomainFields](NECQuadratureCommon_m_DomainFields.md 'BoSSS.Foundation.Quadrature.NonLin.NECQuadratureCommon.m_DomainFields')<br/>if one array entry is null, no mean value evaluation of the corresponding field is needed,<br/>because there is no [INonlinearFluxEx](INonlinearFluxEx.md 'BoSSS.Foundation.INonlinearFluxEx')-object which requires it.<br/>1st index: local edge index, with some offset;<br/>of course, the mean value is equal on all quadrature nodes on an edge, so there is no index <br/>for the quadrature node;<br/> |
| [SubGridBoundaryTreatment](NECQuadratureEdge_SubGridBoundaryTreatment.md 'BoSSS.Foundation.Quadrature.NonLin.NECQuadratureEdge.SubGridBoundaryTreatment') | See [SubGridBoundaryModes](SubGridBoundaryModes.md 'BoSSS.Foundation.SubGridBoundaryModes') |
| [SubGridCellsMarker](NECQuadratureEdge_SubGridCellsMarker.md 'BoSSS.Foundation.Quadrature.NonLin.NECQuadratureEdge.SubGridCellsMarker') | In subgrid mode, i.e. with restricted evaluation, this denotes<br/>which cells are within the subgrid, usually acquired by <br/>[GetBitMaskWithExternal()](CellMask_GetBitMaskWithExternal().md 'BoSSS.Foundation.Grid.CellMask.GetBitMaskWithExternal()') |
| [VectorComponentIndices](NECQuadratureEdge_VectorComponentIndices.md 'BoSSS.Foundation.Quadrature.NonLin.NECQuadratureEdge.VectorComponentIndices') | - Describes which tuples of the domain and parameter variables form vector fields<br/>- Required mainly for non-parallel periodic edges;<br/> |

| Properties | |
| :--- | :--- |
| [IsNonEmpty](NECQuadratureEdge_IsNonEmpty.md 'BoSSS.Foundation.Quadrature.NonLin.NECQuadratureEdge.IsNonEmpty') | true, if this integrator is responsible for any component<br/> |

| Methods | |
| :--- | :--- |
| [EvaluateEx(int, int, QuadRule, MultidimensionalArray)](NECQuadratureEdge_EvaluateEx_mxZVgPDh4ANlJ9d6Imw6sg.md 'BoSSS.Foundation.Quadrature.NonLin.NECQuadratureEdge.EvaluateEx(int, int, BoSSS.Foundation.Quadrature.QuadRule, ilPSP.MultidimensionalArray)') | Integrand evaluation.<br/> |
| [SaveIntegrationResults(int, int, MultidimensionalArray)](NECQuadratureEdge_SaveIntegrationResults_vdq4BMfG8pokV0Aock34Bg.md 'BoSSS.Foundation.Quadrature.NonLin.NECQuadratureEdge.SaveIntegrationResults(int, int, ilPSP.MultidimensionalArray)') | Stores the result of the quadrature.<br/> |
