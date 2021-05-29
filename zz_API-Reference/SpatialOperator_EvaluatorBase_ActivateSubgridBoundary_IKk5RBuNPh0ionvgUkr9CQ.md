#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation](BoSSS_Foundation.md 'BoSSS.Foundation').[SpatialOperator](SpatialOperator.md 'BoSSS.Foundation.SpatialOperator').[EvaluatorBase](SpatialOperator_EvaluatorBase.md 'BoSSS.Foundation.SpatialOperator.EvaluatorBase')
## SpatialOperator.EvaluatorBase.ActivateSubgridBoundary(CellMask, SubGridBoundaryModes) Method
Restricts the evaluation of the operator to a specific cell mask.  
```csharp
public void ActivateSubgridBoundary(BoSSS.Foundation.Grid.CellMask Mask, BoSSS.Foundation.SubGridBoundaryModes subGridBoundaryTreatment=BoSSS.Foundation.SubGridBoundaryModes.BoundaryEdge);
```
#### Parameters
<a name='BoSSS_Foundation_SpatialOperator_EvaluatorBase_ActivateSubgridBoundary(BoSSS_Foundation_Grid_CellMask_BoSSS_Foundation_SubGridBoundaryModes)_Mask'></a>
`Mask` [CellMask](CellMask.md 'BoSSS.Foundation.Grid.CellMask')  
cell mask where the operator should be evaluated  
  
<a name='BoSSS_Foundation_SpatialOperator_EvaluatorBase_ActivateSubgridBoundary(BoSSS_Foundation_Grid_CellMask_BoSSS_Foundation_SubGridBoundaryModes)_subGridBoundaryTreatment'></a>
`subGridBoundaryTreatment` [SubGridBoundaryModes](SubGridBoundaryModes.md 'BoSSS.Foundation.SubGridBoundaryModes')  
defines what is to be done at edges where one neighboring cell is part of the cell mask [Mask](SpatialOperator_EvaluatorBase_ActivateSubgridBoundary_IKk5RBuNPh0ionvgUkr9CQ.md#BoSSS_Foundation_SpatialOperator_EvaluatorBase_ActivateSubgridBoundary(BoSSS_Foundation_Grid_CellMask_BoSSS_Foundation_SubGridBoundaryModes)_Mask 'BoSSS.Foundation.SpatialOperator.EvaluatorBase.ActivateSubgridBoundary(BoSSS.Foundation.Grid.CellMask, BoSSS.Foundation.SubGridBoundaryModes).Mask'),   
but the other neighboring cell is *not* part of the cell mask [Mask](SpatialOperator_EvaluatorBase_ActivateSubgridBoundary_IKk5RBuNPh0ionvgUkr9CQ.md#BoSSS_Foundation_SpatialOperator_EvaluatorBase_ActivateSubgridBoundary(BoSSS_Foundation_Grid_CellMask_BoSSS_Foundation_SubGridBoundaryModes)_Mask 'BoSSS.Foundation.SpatialOperator.EvaluatorBase.ActivateSubgridBoundary(BoSSS.Foundation.Grid.CellMask, BoSSS.Foundation.SubGridBoundaryModes).Mask').  
  

Implements [ActivateSubgridBoundary(CellMask, SubGridBoundaryModes)](IEvaluator_ActivateSubgridBoundary_WNuZI0zQZaFr8EcZkRdRCg.md 'BoSSS.Foundation.IEvaluator.ActivateSubgridBoundary(BoSSS.Foundation.Grid.CellMask, BoSSS.Foundation.SubGridBoundaryModes)')  
