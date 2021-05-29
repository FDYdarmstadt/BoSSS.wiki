#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Quadrature](BoSSS_Foundation_Quadrature.md 'BoSSS.Foundation.Quadrature')
## Quadrature&lt;TQuadRule,TDomain&gt; Class
baseclass for vectorized quadrature  
```csharp
public abstract class Quadrature<TQuadRule,TDomain> :
BoSSS.Foundation.Quadrature.IQuadrature
    where TQuadRule : BoSSS.Foundation.Quadrature.QuadRule
    where TDomain : BoSSS.Foundation.Grid.ExecutionMask
```
#### Type parameters
<a name='BoSSS_Foundation_Quadrature_Quadrature_TQuadRule_TDomain__TQuadRule'></a>
`TQuadRule`  
  
<a name='BoSSS_Foundation_Quadrature_Quadrature_TQuadRule_TDomain__TDomain'></a>
`TDomain`  
  

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; Quadrature&lt;TQuadRule,TDomain&gt;  

Derived  
&#8627; [CellBoundaryQuadrature&lt;TQuadRule&gt;](CellBoundaryQuadrature_TQuadRule_.md 'BoSSS.Foundation.Quadrature.CellBoundaryQuadrature&lt;TQuadRule&gt;')  
&#8627; [CellQuadrature](CellQuadrature.md 'BoSSS.Foundation.Quadrature.CellQuadrature')  
&#8627; [DoubleEdgeQuadrature](DoubleEdgeQuadrature.md 'BoSSS.Foundation.Quadrature.DoubleEdgeQuadrature')  
&#8627; [EdgeQuadrature](EdgeQuadrature.md 'BoSSS.Foundation.Quadrature.EdgeQuadrature')  

Implements [IQuadrature](IQuadrature.md 'BoSSS.Foundation.Quadrature.IQuadrature')  

| Constructors | |
| :--- | :--- |
| [Quadrature(int[], GridData, IQuadratureScheme&lt;TQuadRule,TDomain&gt;, int, CoordinateSystem)](Quadrature_TQuadRule_TDomain___ctor_lKv8oIBmmB6LlkSAB2qmtA.md 'BoSSS.Foundation.Quadrature.Quadrature&lt;TQuadRule,TDomain&gt;.Quadrature(int[], BoSSS.Foundation.Grid.Classic.GridData, BoSSS.Foundation.Quadrature.IQuadratureScheme&lt;TQuadRule,TDomain&gt;, int, BoSSS.Foundation.Quadrature.CoordinateSystem)') | Alternative constructor that allows for the usage of a scheme<br/>instead of a compiled quadrature rule.<br/> |
| [Quadrature(int[], IGridData, ICompositeQuadRule&lt;TQuadRule&gt;, CoordinateSystem)](Quadrature_TQuadRule_TDomain___ctor_Mj0zqA0I_Z6Dt82RpDMsHw.md 'BoSSS.Foundation.Quadrature.Quadrature&lt;TQuadRule,TDomain&gt;.Quadrature(int[], BoSSS.Foundation.Grid.IGridData, BoSSS.Foundation.Quadrature.ICompositeQuadRule&lt;TQuadRule&gt;, BoSSS.Foundation.Quadrature.CoordinateSystem)') | Standard constructor<br/> |

| Fields | |
| :--- | :--- |
| [gridData](Quadrature_TQuadRule_TDomain__gridData.md 'BoSSS.Foundation.Quadrature.Quadrature&lt;TQuadRule,TDomain&gt;.gridData') | The grid on which this quadrature object operates on.<br/> |
| [m_compositeRule](Quadrature_TQuadRule_TDomain__m_compositeRule.md 'BoSSS.Foundation.Quadrature.Quadrature&lt;TQuadRule,TDomain&gt;.m_compositeRule') | Quadrature domain (which cells/edges)<br/>and quadrature rules.<br/> |
| [m_EvalResults](Quadrature_TQuadRule_TDomain__m_EvalResults.md 'BoSSS.Foundation.Quadrature.Quadrature&lt;TQuadRule,TDomain&gt;.m_EvalResults') | results of evaluation<br /><br/>1st index: quadrature item (cell, edge)<br /><br/>2nd index: quadrature node <br /><br/>3rd to ([IntegralCompDim](Quadrature_TQuadRule_TDomain__IntegralCompDim.md 'BoSSS.Foundation.Quadrature.Quadrature&lt;TQuadRule,TDomain&gt;.IntegralCompDim').Length + 2)-th index: integral components<br/> |
| [m_EvalResultsCollapsed](Quadrature_TQuadRule_TDomain__m_EvalResultsCollapsed.md 'BoSSS.Foundation.Quadrature.Quadrature&lt;TQuadRule,TDomain&gt;.m_EvalResultsCollapsed') | shallow copy of [m_EvalResults](Quadrature_TQuadRule_TDomain__m_EvalResults.md 'BoSSS.Foundation.Quadrature.Quadrature&lt;TQuadRule,TDomain&gt;.m_EvalResults'), where the last ([IntegralCompDim](Quadrature_TQuadRule_TDomain__IntegralCompDim.md 'BoSSS.Foundation.Quadrature.Quadrature&lt;TQuadRule,TDomain&gt;.IntegralCompDim').Length) <br/>indices/dimensions ale collapsed into one.<br/> |
| [m_IntegralsComponent](Quadrature_TQuadRule_TDomain__m_IntegralsComponent.md 'BoSSS.Foundation.Quadrature.Quadrature&lt;TQuadRule,TDomain&gt;.m_IntegralsComponent') | see [IntegralCompDim](Quadrature_TQuadRule_TDomain__IntegralCompDim.md 'BoSSS.Foundation.Quadrature.Quadrature&lt;TQuadRule,TDomain&gt;.IntegralCompDim') |
| [m_QuadResults](Quadrature_TQuadRule_TDomain__m_QuadResults.md 'BoSSS.Foundation.Quadrature.Quadrature&lt;TQuadRule,TDomain&gt;.m_QuadResults') | results of quadrature<br /><br/>1st index: quadrature item (cell, edge)<br /><br/>2nd to ([IntegralCompDim](Quadrature_TQuadRule_TDomain__IntegralCompDim.md 'BoSSS.Foundation.Quadrature.Quadrature&lt;TQuadRule,TDomain&gt;.IntegralCompDim').Length + 1)-th index: integral components<br/> |
| [m_QuadResultsCollapsed](Quadrature_TQuadRule_TDomain__m_QuadResultsCollapsed.md 'BoSSS.Foundation.Quadrature.Quadrature&lt;TQuadRule,TDomain&gt;.m_QuadResultsCollapsed') | shallow copy of [m_QuadResults](Quadrature_TQuadRule_TDomain__m_QuadResults.md 'BoSSS.Foundation.Quadrature.Quadrature&lt;TQuadRule,TDomain&gt;.m_QuadResults'), where the last ([IntegralCompDim](Quadrature_TQuadRule_TDomain__IntegralCompDim.md 'BoSSS.Foundation.Quadrature.Quadrature&lt;TQuadRule,TDomain&gt;.IntegralCompDim').Length) <br/>indices/dimensions ale collapsed into one.<br/> |
| [m_TotalNoOfIntegralsPerItem](Quadrature_TQuadRule_TDomain__m_TotalNoOfIntegralsPerItem.md 'BoSSS.Foundation.Quadrature.Quadrature&lt;TQuadRule,TDomain&gt;.m_TotalNoOfIntegralsPerItem') | The total number of integrals per cell;<br/> |

| Properties | |
| :--- | :--- |
| [ChunkDataLimitOverride](Quadrature_TQuadRule_TDomain__ChunkDataLimitOverride.md 'BoSSS.Foundation.Quadrature.Quadrature&lt;TQuadRule,TDomain&gt;.ChunkDataLimitOverride') | - if smaller or equal 0, ignored; (default) <br/>- otherwise, an override to the global variable [CHUNK_DATA_LIMIT](Quadrature_Bulksize_CHUNK_DATA_LIMIT.md 'BoSSS.Foundation.Quadrature.Quadrature_Bulksize.CHUNK_DATA_LIMIT') |
| [CoordinateSystem](Quadrature_TQuadRule_TDomain__CoordinateSystem.md 'BoSSS.Foundation.Quadrature.Quadrature&lt;TQuadRule,TDomain&gt;.CoordinateSystem') | whether the integration should be performed in the reference or the physical coordinate system<br/> |
| [CurrentRule](Quadrature_TQuadRule_TDomain__CurrentRule.md 'BoSSS.Foundation.Quadrature.Quadrature&lt;TQuadRule,TDomain&gt;.CurrentRule') | the quadrature rule used for the current evaluation, only <br/>available during the call to [Evaluate(int, int, TQuadRule, MultidimensionalArray)](Quadrature_TQuadRule_TDomain__Evaluate_pnmIgo4GOh6U9xc4pTMQwQ.md 'BoSSS.Foundation.Quadrature.Quadrature&lt;TQuadRule,TDomain&gt;.Evaluate(int, int, TQuadRule, ilPSP.MultidimensionalArray)') |
| [CurrentRuleRefElementIndex](Quadrature_TQuadRule_TDomain__CurrentRuleRefElementIndex.md 'BoSSS.Foundation.Quadrature.Quadrature&lt;TQuadRule,TDomain&gt;.CurrentRuleRefElementIndex') | For the currently used quadrature rule (see [CurrentRule](Quadrature_TQuadRule_TDomain__CurrentRule.md 'BoSSS.Foundation.Quadrature.Quadrature&lt;TQuadRule,TDomain&gt;.CurrentRule')),<br/>the index of the reference element for which the rule is valid.<br/> |
| [CustomTimers](Quadrature_TQuadRule_TDomain__CustomTimers.md 'BoSSS.Foundation.Quadrature.Quadrature&lt;TQuadRule,TDomain&gt;.CustomTimers') | Additional timers, which may be derived in derived classes, that are added to the performance analysis.<br/> |
| [CustomTimers_Names](Quadrature_TQuadRule_TDomain__CustomTimers_Names.md 'BoSSS.Foundation.Quadrature.Quadrature&lt;TQuadRule,TDomain&gt;.CustomTimers_Names') | Names of the custom timers (see [CustomTimers](Quadrature_TQuadRule_TDomain__CustomTimers.md 'BoSSS.Foundation.Quadrature.Quadrature&lt;TQuadRule,TDomain&gt;.CustomTimers')), for reference reasons in the log files.<br/>Index correlates with [CustomTimers](Quadrature_TQuadRule_TDomain__CustomTimers.md 'BoSSS.Foundation.Quadrature.Quadrature&lt;TQuadRule,TDomain&gt;.CustomTimers');<br/> |
| [CustomTimers_RootPointer](Quadrature_TQuadRule_TDomain__CustomTimers_RootPointer.md 'BoSSS.Foundation.Quadrature.Quadrature&lt;TQuadRule,TDomain&gt;.CustomTimers_RootPointer') | If one wants to establish a call tree among the custom timers, one can use this.<br/> |
| [GridDat](Quadrature_TQuadRule_TDomain__GridDat.md 'BoSSS.Foundation.Quadrature.Quadrature&lt;TQuadRule,TDomain&gt;.GridDat') | The grid on which this quadrature object operates on.<br/> |
| [IntegralCompDim](Quadrature_TQuadRule_TDomain__IntegralCompDim.md 'BoSSS.Foundation.Quadrature.Quadrature&lt;TQuadRule,TDomain&gt;.IntegralCompDim') | Integrand dimension (the integrand can be a tensor, and this are its dimensions).<br/> |

| Methods | |
| :--- | :--- |
| [AllocateBuffers(int, NodeSet)](Quadrature_TQuadRule_TDomain__AllocateBuffers_fxYd3F19fu8Q030_KHbKnQ.md 'BoSSS.Foundation.Quadrature.Quadrature&lt;TQuadRule,TDomain&gt;.AllocateBuffers(int, BoSSS.Foundation.NodeSet)') | 2nd phase of quadrature: allocation of memory for <br/>the [Evaluate(int, int, TQuadRule, MultidimensionalArray)](Quadrature_TQuadRule_TDomain__Evaluate_pnmIgo4GOh6U9xc4pTMQwQ.md 'BoSSS.Foundation.Quadrature.Quadrature&lt;TQuadRule,TDomain&gt;.Evaluate(int, int, TQuadRule, ilPSP.MultidimensionalArray)')-method;<br/>Called whenever the node set or the number of cells per evaluation is changed;<br/> |
| [AllocateBuffersInternal(int, NodeSet)](Quadrature_TQuadRule_TDomain__AllocateBuffersInternal_W9nbKut7hr5ZYKN_nlUdcg.md 'BoSSS.Foundation.Quadrature.Quadrature&lt;TQuadRule,TDomain&gt;.AllocateBuffersInternal(int, BoSSS.Foundation.NodeSet)') | 2nd phase of quadrature: allocation of memory for <br/>the [Evaluate(int, int, TQuadRule, MultidimensionalArray)](Quadrature_TQuadRule_TDomain__Evaluate_pnmIgo4GOh6U9xc4pTMQwQ.md 'BoSSS.Foundation.Quadrature.Quadrature&lt;TQuadRule,TDomain&gt;.Evaluate(int, int, TQuadRule, ilPSP.MultidimensionalArray)')-method;<br/>Called whenever the node set or the number of cells per evaluation is changed;<br/> |
| [CheckQuadratureChunk(int, int, int)](Quadrature_TQuadRule_TDomain__CheckQuadratureChunk_5lB9f6pO3WiqmXhtwjlH3A.md 'BoSSS.Foundation.Quadrature.Quadrature&lt;TQuadRule,TDomain&gt;.CheckQuadratureChunk(int, int, int)') | various checks for the current quadrature check - only called in DEBUG mode;<br/> |
| [DoQuadrature(TQuadRule, int, int)](Quadrature_TQuadRule_TDomain__DoQuadrature_qFT5638w949xrp_0Ijeq7w.md 'BoSSS.Foundation.Quadrature.Quadrature&lt;TQuadRule,TDomain&gt;.DoQuadrature(TQuadRule, int, int)') | performs the quadrature<br/> |
| [Evaluate(int, int, TQuadRule, MultidimensionalArray)](Quadrature_TQuadRule_TDomain__Evaluate_pnmIgo4GOh6U9xc4pTMQwQ.md 'BoSSS.Foundation.Quadrature.Quadrature&lt;TQuadRule,TDomain&gt;.Evaluate(int, int, TQuadRule, ilPSP.MultidimensionalArray)') | 3rd phase of quadrature: vectorized evaluation of the integrand.<br/>Override this method to implement the integrand;<br/> |
| [Execute()](Quadrature_TQuadRule_TDomain__Execute().md 'BoSSS.Foundation.Quadrature.Quadrature&lt;TQuadRule,TDomain&gt;.Execute()') | performs an integration over cells or edges in the composite rule provided to the constructor;<br/> |
| [GetScalingsForLinearElements(int, int)](Quadrature_TQuadRule_TDomain__GetScalingsForLinearElements_GwIY7hXPakd0kGcfPAaoSg.md 'BoSSS.Foundation.Quadrature.Quadrature&lt;TQuadRule,TDomain&gt;.GetScalingsForLinearElements(int, int)') | Implement this method by returning the correct scaling factors for<br/>elements with a linear mapping of the domain of integration (e.g., cell volumes).<br/> |
| [GetScalingsForNonlinElements(int, int)](Quadrature_TQuadRule_TDomain__GetScalingsForNonlinElements_0_su2kdUt9sySO2edjDxRg.md 'BoSSS.Foundation.Quadrature.Quadrature&lt;TQuadRule,TDomain&gt;.GetScalingsForNonlinElements(int, int)') | Returns Scaling metrics for<br/>elements with a non-linear mapping of the domain of integration (e.g., cell volumes).<br/> |
| [NextPart(bool, int, int, int)](Quadrature_TQuadRule_TDomain__NextPart_kNOO8S+qxNJunDoVebRsFA.md 'BoSSS.Foundation.Quadrature.Quadrature&lt;TQuadRule,TDomain&gt;.NextPart(bool, int, int, int)') | identifies the chunk of elements (edges or cells), starting from [i0](Quadrature_TQuadRule_TDomain__NextPart_kNOO8S+qxNJunDoVebRsFA.md#BoSSS_Foundation_Quadrature_Quadrature_TQuadRule_TDomain__NextPart(bool_int_int_int)_i0 'BoSSS.Foundation.Quadrature.Quadrature&lt;TQuadRule,TDomain&gt;.NextPart(bool, int, int, int).i0')<br/>which are all either linear or all non-linear.<br/> |
| [QuadNodesChanged(NodeSet)](Quadrature_TQuadRule_TDomain__QuadNodesChanged_E8zfT4w3m7SzfEDn8HWZDw.md 'BoSSS.Foundation.Quadrature.Quadrature&lt;TQuadRule,TDomain&gt;.QuadNodesChanged(BoSSS.Foundation.NodeSet)') | 1st Phase of quadrature: preparation of nodes;<br/>This method will be called whenever a new <br/>node set family was locked, i.e. whenever the set of quadrature nodes is changed.<br/> |
| [SaveIntegrationResults(int, int, MultidimensionalArray)](Quadrature_TQuadRule_TDomain__SaveIntegrationResults_cR4AjLMY43Y0kOANoMzd6g.md 'BoSSS.Foundation.Quadrature.Quadrature&lt;TQuadRule,TDomain&gt;.SaveIntegrationResults(int, int, ilPSP.MultidimensionalArray)') | 4th (and final) phase of quadrature: save the results somewhere;<br/>Override this method to write the results of the quadrature from temporary buffers<br/>to wherever they belong<br/> |
