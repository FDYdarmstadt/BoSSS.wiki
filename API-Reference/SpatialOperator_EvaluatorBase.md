#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation](BoSSS_Foundation.md 'BoSSS.Foundation').[SpatialOperator](SpatialOperator.md 'BoSSS.Foundation.SpatialOperator')
## SpatialOperator.EvaluatorBase Class
Container for the evaluation of nonlinear fluxes/sources  
```csharp
public abstract class SpatialOperator.EvaluatorBase :
BoSSS.Foundation.IEvaluator
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; EvaluatorBase  

Derived  
&#8627; [EvaluatorLinear](SpatialOperator_EvaluatorLinear.md 'BoSSS.Foundation.SpatialOperator.EvaluatorLinear')  
&#8627; [EvaluatorNonLin](SpatialOperator_EvaluatorNonLin.md 'BoSSS.Foundation.SpatialOperator.EvaluatorNonLin')  

Implements [IEvaluator](IEvaluator.md 'BoSSS.Foundation.IEvaluator')  

| Constructors | |
| :--- | :--- |
| [EvaluatorBase(SpatialOperator, UnsetteledCoordinateMapping, IList&lt;DGField&gt;, UnsetteledCoordinateMapping)](SpatialOperator_EvaluatorBase__ctor_r15SSxsHMvYP7s5H1eJuLg.md 'BoSSS.Foundation.SpatialOperator.EvaluatorBase.EvaluatorBase(BoSSS.Foundation.SpatialOperator, BoSSS.Foundation.UnsetteledCoordinateMapping, System.Collections.Generic.IList&lt;BoSSS.Foundation.DGField&gt;, BoSSS.Foundation.UnsetteledCoordinateMapping)') | ctor<br/> |

| Fields | |
| :--- | :--- |
| [m_Parameters](SpatialOperator_EvaluatorBase_m_Parameters.md 'BoSSS.Foundation.SpatialOperator.EvaluatorBase.m_Parameters') | [Parameters](SpatialOperator_EvaluatorBase_Parameters.md 'BoSSS.Foundation.SpatialOperator.EvaluatorBase.Parameters') |
| [m_SubGrid_InCells](SpatialOperator_EvaluatorBase_m_SubGrid_InCells.md 'BoSSS.Foundation.SpatialOperator.EvaluatorBase.m_SubGrid_InCells') |  |
| [m_TRX](SpatialOperator_EvaluatorBase_m_TRX.md 'BoSSS.Foundation.SpatialOperator.EvaluatorBase.m_TRX') | Transceiver for the fields within [DomainMapping](SpatialOperator_EvaluatorBase_DomainMapping.md 'BoSSS.Foundation.SpatialOperator.EvaluatorBase.DomainMapping') |

| Properties | |
| :--- | :--- |
| [CodomainMapping](SpatialOperator_EvaluatorBase_CodomainMapping.md 'BoSSS.Foundation.SpatialOperator.EvaluatorBase.CodomainMapping') | coordinate mapping for the codomain variables;<br/> |
| [DomainMapping](SpatialOperator_EvaluatorBase_DomainMapping.md 'BoSSS.Foundation.SpatialOperator.EvaluatorBase.DomainMapping') | coordinate mapping for the domain variables;<br/> |
| [GridData](SpatialOperator_EvaluatorBase_GridData.md 'BoSSS.Foundation.SpatialOperator.EvaluatorBase.GridData') | Grid, on which this evaluator operates on.<br/> |
| [MPITtransceive](SpatialOperator_EvaluatorBase_MPITtransceive.md 'BoSSS.Foundation.SpatialOperator.EvaluatorBase.MPITtransceive') | Turn MPI sending/receiving of parameters and domain fields on/off.<br/> |
| [Owner](SpatialOperator_EvaluatorBase_Owner.md 'BoSSS.Foundation.SpatialOperator.EvaluatorBase.Owner') | the operator used to construct this object<br/> |
| [Parameters](SpatialOperator_EvaluatorBase_Parameters.md 'BoSSS.Foundation.SpatialOperator.EvaluatorBase.Parameters') | parameter mapping<br/> |
| [SubGridBoundaryTreatment](SpatialOperator_EvaluatorBase_SubGridBoundaryTreatment.md 'BoSSS.Foundation.SpatialOperator.EvaluatorBase.SubGridBoundaryTreatment') | State set by [ActivateSubgridBoundary(CellMask, SubGridBoundaryModes)](SpatialOperator_EvaluatorBase_ActivateSubgridBoundary_IKk5RBuNPh0ionvgUkr9CQ.md 'BoSSS.Foundation.SpatialOperator.EvaluatorBase.ActivateSubgridBoundary(BoSSS.Foundation.Grid.CellMask, BoSSS.Foundation.SubGridBoundaryModes)') |
| [time](SpatialOperator_EvaluatorBase_time.md 'BoSSS.Foundation.SpatialOperator.EvaluatorBase.time') | Time passed e.g. to [time](CommonParams_time.md 'BoSSS.Foundation.CommonParams.time'), [time](CommonParamsBnd_time.md 'BoSSS.Foundation.CommonParamsBnd.time') and [time](CommonParamsVol_time.md 'BoSSS.Foundation.CommonParamsVol.time').<br/> |

| Methods | |
| :--- | :--- |
| [ActivateSubgridBoundary(CellMask, SubGridBoundaryModes)](SpatialOperator_EvaluatorBase_ActivateSubgridBoundary_IKk5RBuNPh0ionvgUkr9CQ.md 'BoSSS.Foundation.SpatialOperator.EvaluatorBase.ActivateSubgridBoundary(BoSSS.Foundation.Grid.CellMask, BoSSS.Foundation.SubGridBoundaryModes)') | Restricts the evaluation of the operator to a specific cell mask.<br/> |
| [GetTrxFields()](SpatialOperator_EvaluatorBase_GetTrxFields().md 'BoSSS.Foundation.SpatialOperator.EvaluatorBase.GetTrxFields()') | Should return all DG fields which should be exchanged, see [m_TRX](SpatialOperator_EvaluatorBase_m_TRX.md 'BoSSS.Foundation.SpatialOperator.EvaluatorBase.m_TRX').<br/> |
| [UpdateCoefficients()](SpatialOperator_EvaluatorBase_UpdateCoefficients().md 'BoSSS.Foundation.SpatialOperator.EvaluatorBase.UpdateCoefficients()') | Sets the coefficients for all equation components of the operator which implement [IEquationComponentCoefficient](IEquationComponentCoefficient.md 'BoSSS.Foundation.IEquationComponentCoefficient').<br/> |
