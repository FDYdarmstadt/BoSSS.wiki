#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation](BoSSS_Foundation.md 'BoSSS.Foundation').[SpatialOperator](SpatialOperator.md 'BoSSS.Foundation.SpatialOperator')
## SpatialOperator.FDJacobianBuilder Class
Computes the (approximate) Jacobian matrix of the spatial operator by finite differences.  
```csharp
public class SpatialOperator.FDJacobianBuilder :
BoSSS.Foundation.IEvaluatorLinear,
BoSSS.Foundation.IEvaluator
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; FDJacobianBuilder  

Implements [IEvaluatorLinear](IEvaluatorLinear.md 'BoSSS.Foundation.IEvaluatorLinear'), [IEvaluator](IEvaluator.md 'BoSSS.Foundation.IEvaluator')  

| Constructors | |
| :--- | :--- |
| [FDJacobianBuilder(IEvaluatorNonLin, Action&lt;double,IEnumerable&lt;DGField&gt;,IEnumerable&lt;DGField&gt;&gt;)](SpatialOperator_FDJacobianBuilder__ctor_R3Smnq5sY+dy5+cQPariww.md 'BoSSS.Foundation.SpatialOperator.FDJacobianBuilder.FDJacobianBuilder(BoSSS.Foundation.IEvaluatorNonLin, System.Action&lt;double,System.Collections.Generic.IEnumerable&lt;BoSSS.Foundation.DGField&gt;,System.Collections.Generic.IEnumerable&lt;BoSSS.Foundation.DGField&gt;&gt;)') | Not for direct user interaction<br/> |

| Fields | |
| :--- | :--- |
| [ColorLists](SpatialOperator_FDJacobianBuilder_ColorLists.md 'BoSSS.Foundation.SpatialOperator.FDJacobianBuilder.ColorLists') | - 1st index: enumeration of color lists<br/>- 2nd index: enumeration of cells in color list<br/>- content: local cell index in which an Epsilon-distortion is applied<br/> |
| [eps](SpatialOperator_FDJacobianBuilder_eps.md 'BoSSS.Foundation.SpatialOperator.FDJacobianBuilder.eps') | Approximately the square root of the machine epsilon.<br/> |
| [ExternalColorLists](SpatialOperator_FDJacobianBuilder_ExternalColorLists.md 'BoSSS.Foundation.SpatialOperator.FDJacobianBuilder.ExternalColorLists') | Cells which are distorted on an other processor, but influence the result on this processor<br/>- 1st index: correlates to 1st index of [ColorLists](SpatialOperator_FDJacobianBuilder_ColorLists.md 'BoSSS.Foundation.SpatialOperator.FDJacobianBuilder.ColorLists')<br/>- 2nd index: enumeration of cells<br/>- content: some external cell index; this determines the column index of the finite difference result into the Jacobian matrix<br/> |
| [ExternalColorListsNeighbors](SpatialOperator_FDJacobianBuilder_ExternalColorListsNeighbors.md 'BoSSS.Foundation.SpatialOperator.FDJacobianBuilder.ExternalColorListsNeighbors') | - 1st index: correlates to 1st index of [ColorLists](SpatialOperator_FDJacobianBuilder_ColorLists.md 'BoSSS.Foundation.SpatialOperator.FDJacobianBuilder.ColorLists')<br/>- 2nd index: correlates with 2nd index of [ExternalColorLists](SpatialOperator_FDJacobianBuilder_ExternalColorLists.md 'BoSSS.Foundation.SpatialOperator.FDJacobianBuilder.ExternalColorLists')<br/>- 3rd index: enumeration<br/>- content: a local cell index of some cell which is affected by an epsilon-distortion on some other processor; this determines the row index of the finite difference result into the Jacobian matrix<br/> |

| Properties | |
| :--- | :--- |
| [CodomainMapping](SpatialOperator_FDJacobianBuilder_CodomainMapping.md 'BoSSS.Foundation.SpatialOperator.FDJacobianBuilder.CodomainMapping') |  |
| [DomainMapping](SpatialOperator_FDJacobianBuilder_DomainMapping.md 'BoSSS.Foundation.SpatialOperator.FDJacobianBuilder.DomainMapping') |  |
| [Eps](SpatialOperator_FDJacobianBuilder_Eps.md 'BoSSS.Foundation.SpatialOperator.FDJacobianBuilder.Eps') | Epsilon used for the finite difference<br/> |
| [Eval](SpatialOperator_FDJacobianBuilder_Eval.md 'BoSSS.Foundation.SpatialOperator.FDJacobianBuilder.Eval') | Internally used evaluation for finite differences<br/> |
| [GridData](SpatialOperator_FDJacobianBuilder_GridData.md 'BoSSS.Foundation.SpatialOperator.FDJacobianBuilder.GridData') | Grid<br/> |
| [MPITtransceive](SpatialOperator_FDJacobianBuilder_MPITtransceive.md 'BoSSS.Foundation.SpatialOperator.FDJacobianBuilder.MPITtransceive') | can be dangerous to turn off<br/> |
| [Owner](SpatialOperator_FDJacobianBuilder_Owner.md 'BoSSS.Foundation.SpatialOperator.FDJacobianBuilder.Owner') |  |
| [Parameters](SpatialOperator_FDJacobianBuilder_Parameters.md 'BoSSS.Foundation.SpatialOperator.FDJacobianBuilder.Parameters') |  |
| [SubGridBoundaryTreatment](SpatialOperator_FDJacobianBuilder_SubGridBoundaryTreatment.md 'BoSSS.Foundation.SpatialOperator.FDJacobianBuilder.SubGridBoundaryTreatment') |  |
| [time](SpatialOperator_FDJacobianBuilder_time.md 'BoSSS.Foundation.SpatialOperator.FDJacobianBuilder.time') |  |

| Methods | |
| :--- | :--- |
| [ActivateSubgridBoundary(CellMask, SubGridBoundaryModes)](SpatialOperator_FDJacobianBuilder_ActivateSubgridBoundary_YT5sIlBsg1tuFnmtXLABXQ.md 'BoSSS.Foundation.SpatialOperator.FDJacobianBuilder.ActivateSubgridBoundary(BoSSS.Foundation.Grid.CellMask, BoSSS.Foundation.SubGridBoundaryModes)') |  |
| [BuildOneByOneColoring()](SpatialOperator_FDJacobianBuilder_BuildOneByOneColoring().md 'BoSSS.Foundation.SpatialOperator.FDJacobianBuilder.BuildOneByOneColoring()') | coloring with one cell at a pass<br/> |
| [BuildOptimizedGridColoring()](SpatialOperator_FDJacobianBuilder_BuildOptimizedGridColoring().md 'BoSSS.Foundation.SpatialOperator.FDJacobianBuilder.BuildOptimizedGridColoring()') | coloring which exploits presumed locality of the DG operator<br/> |
| [ComputeAffine&lt;V&gt;(V)](SpatialOperator_FDJacobianBuilder_ComputeAffine_1QkkuMRLHqwXyZstkUbg5A.md 'BoSSS.Foundation.SpatialOperator.FDJacobianBuilder.ComputeAffine&lt;V&gt;(V)') | Evaluation at the linearization point<br/> |
| [ComputeMatrix&lt;M,V&gt;(M, V, double)](SpatialOperator_FDJacobianBuilder_ComputeMatrix_m+rMNuwPzyDX_vj29toBAA.md 'BoSSS.Foundation.SpatialOperator.FDJacobianBuilder.ComputeMatrix&lt;M,V&gt;(M, V, double)') | computes a approximate linearization of the operator in the form <br/>\f[<br/>   \mathcal{M} U + \mathcal{B}.<br/>\f]<br/> |
