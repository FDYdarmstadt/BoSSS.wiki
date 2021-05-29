#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation](BoSSS_Foundation.md 'BoSSS.Foundation')
## IEvaluator Interface
Evaluation and matrix assembly of Spatial operators  
```csharp
public interface IEvaluator
```

Derived  
&#8627; [InternalBla](ConstantTemporalOperator_InternalBla.md 'BoSSS.Foundation.ConstantTemporalOperator.InternalBla')  
&#8627; [IEvaluatorLinear](IEvaluatorLinear.md 'BoSSS.Foundation.IEvaluatorLinear')  
&#8627; [IEvaluatorNonLin](IEvaluatorNonLin.md 'BoSSS.Foundation.IEvaluatorNonLin')  
&#8627; [EvaluatorBase](SpatialOperator_EvaluatorBase.md 'BoSSS.Foundation.SpatialOperator.EvaluatorBase')  
&#8627; [EvaluatorLinear](SpatialOperator_EvaluatorLinear.md 'BoSSS.Foundation.SpatialOperator.EvaluatorLinear')  
&#8627; [EvaluatorNonLin](SpatialOperator_EvaluatorNonLin.md 'BoSSS.Foundation.SpatialOperator.EvaluatorNonLin')  
&#8627; [FDJacobianBuilder](SpatialOperator_FDJacobianBuilder.md 'BoSSS.Foundation.SpatialOperator.FDJacobianBuilder')  

| Properties | |
| :--- | :--- |
| [CodomainMapping](IEvaluator_CodomainMapping.md 'BoSSS.Foundation.IEvaluator.CodomainMapping') | coordinate mapping for the co-domain variables (test functions, row mapping for matrix assembly, output of operator).<br/> |
| [DomainMapping](IEvaluator_DomainMapping.md 'BoSSS.Foundation.IEvaluator.DomainMapping') | coordinate mapping for the domain variables (trial functions, column mapping for matrix assembly, input of operator).<br/> |
| [GridData](IEvaluator_GridData.md 'BoSSS.Foundation.IEvaluator.GridData') | Grid, on which this evaluator operates on.<br/> |
| [MPITtransceive](IEvaluator_MPITtransceive.md 'BoSSS.Foundation.IEvaluator.MPITtransceive') | Turn MPI sending/receiving of parameters and domain fields on/off.<br/> |
| [Owner](IEvaluator_Owner.md 'BoSSS.Foundation.IEvaluator.Owner') | The pointer to a owner object, which totally contradicts the original idea of object-orientation. Hehe.<br/> |
| [Parameters](IEvaluator_Parameters.md 'BoSSS.Foundation.IEvaluator.Parameters') | List of parameter fields, correlates with [ParameterVar](SpatialOperator_ParameterVar.md 'BoSSS.Foundation.SpatialOperator.ParameterVar').<br/> |
| [SubGridBoundaryTreatment](IEvaluator_SubGridBoundaryTreatment.md 'BoSSS.Foundation.IEvaluator.SubGridBoundaryTreatment') | Actual value set by [ActivateSubgridBoundary(CellMask, SubGridBoundaryModes)](IEvaluator_ActivateSubgridBoundary_WNuZI0zQZaFr8EcZkRdRCg.md 'BoSSS.Foundation.IEvaluator.ActivateSubgridBoundary(BoSSS.Foundation.Grid.CellMask, BoSSS.Foundation.SubGridBoundaryModes)') |
| [time](IEvaluator_time.md 'BoSSS.Foundation.IEvaluator.time') | Time passed e.g. to [time](CommonParams_time.md 'BoSSS.Foundation.CommonParams.time'), [time](CommonParamsBnd_time.md 'BoSSS.Foundation.CommonParamsBnd.time') and [time](CommonParamsVol_time.md 'BoSSS.Foundation.CommonParamsVol.time').<br/> |

| Methods | |
| :--- | :--- |
| [ActivateSubgridBoundary(CellMask, SubGridBoundaryModes)](IEvaluator_ActivateSubgridBoundary_WNuZI0zQZaFr8EcZkRdRCg.md 'BoSSS.Foundation.IEvaluator.ActivateSubgridBoundary(BoSSS.Foundation.Grid.CellMask, BoSSS.Foundation.SubGridBoundaryModes)') | Turns on  the sub-grid thing uses for local-time-stepping.<br/> |
