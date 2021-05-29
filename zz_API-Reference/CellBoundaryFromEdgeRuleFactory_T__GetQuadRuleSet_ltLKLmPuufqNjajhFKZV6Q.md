#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Quadrature](BoSSS_Foundation_Quadrature.md 'BoSSS.Foundation.Quadrature').[CellBoundaryFromEdgeRuleFactory&lt;T&gt;](CellBoundaryFromEdgeRuleFactory_T_.md 'BoSSS.Foundation.Quadrature.CellBoundaryFromEdgeRuleFactory&lt;T&gt;')
## CellBoundaryFromEdgeRuleFactory&lt;T&gt;.GetQuadRuleSet(ExecutionMask, int) Method
Uses the given edge rule factory to create quadrature rules for  
the boundaries of all cells in [mask](CellBoundaryFromEdgeRuleFactory_T__GetQuadRuleSet_ltLKLmPuufqNjajhFKZV6Q.md#BoSSS_Foundation_Quadrature_CellBoundaryFromEdgeRuleFactory_T__GetQuadRuleSet(BoSSS_Foundation_Grid_ExecutionMask_int)_mask 'BoSSS.Foundation.Quadrature.CellBoundaryFromEdgeRuleFactory&lt;T&gt;.GetQuadRuleSet(BoSSS.Foundation.Grid.ExecutionMask, int).mask').  
```csharp
public System.Collections.Generic.IEnumerable<BoSSS.Foundation.Quadrature.IChunkRulePair<T>> GetQuadRuleSet(BoSSS.Foundation.Grid.ExecutionMask mask, int order);
```
#### Parameters
<a name='BoSSS_Foundation_Quadrature_CellBoundaryFromEdgeRuleFactory_T__GetQuadRuleSet(BoSSS_Foundation_Grid_ExecutionMask_int)_mask'></a>
`mask` [ExecutionMask](ExecutionMask.md 'BoSSS.Foundation.Grid.ExecutionMask')  
A <b>
  <see cref="T:BoSSS.Foundation.Grid.CellMask" />
</b> containing all cells to be  
integrated over.  
  
<a name='BoSSS_Foundation_Quadrature_CellBoundaryFromEdgeRuleFactory_T__GetQuadRuleSet(BoSSS_Foundation_Grid_ExecutionMask_int)_order'></a>
`order` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
[GetQuadRuleSet(ExecutionMask, int)](IQuadRuleFactory_TQuadRule__GetQuadRuleSet_0Xkp4QWCevhP6NhryBc_bA.md 'BoSSS.Foundation.Quadrature.IQuadRuleFactory&lt;TQuadRule&gt;.GetQuadRuleSet(BoSSS.Foundation.Grid.ExecutionMask, int)')
  
#### Returns
[System.Collections.Generic.IEnumerable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')[BoSSS.Foundation.Quadrature.IChunkRulePair&lt;](IChunkRulePair_TQuadRule_.md 'BoSSS.Foundation.Quadrature.IChunkRulePair&lt;TQuadRule&gt;')[T](CellBoundaryFromEdgeRuleFactory_T_.md#BoSSS_Foundation_Quadrature_CellBoundaryFromEdgeRuleFactory_T__T 'BoSSS.Foundation.Quadrature.CellBoundaryFromEdgeRuleFactory&lt;T&gt;.T')[&gt;](IChunkRulePair_TQuadRule_.md 'BoSSS.Foundation.Quadrature.IChunkRulePair&lt;TQuadRule&gt;')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')  
Quadrature rules for the boundary of all cells in  
[mask](CellBoundaryFromEdgeRuleFactory_T__GetQuadRuleSet_ltLKLmPuufqNjajhFKZV6Q.md#BoSSS_Foundation_Quadrature_CellBoundaryFromEdgeRuleFactory_T__GetQuadRuleSet(BoSSS_Foundation_Grid_ExecutionMask_int)_mask 'BoSSS.Foundation.Quadrature.CellBoundaryFromEdgeRuleFactory&lt;T&gt;.GetQuadRuleSet(BoSSS.Foundation.Grid.ExecutionMask, int).mask') in the volume coordinate system.  

Implements [GetQuadRuleSet(ExecutionMask, int)](IQuadRuleFactory_TQuadRule__GetQuadRuleSet_0Xkp4QWCevhP6NhryBc_bA.md 'BoSSS.Foundation.Quadrature.IQuadRuleFactory&lt;TQuadRule&gt;.GetQuadRuleSet(BoSSS.Foundation.Grid.ExecutionMask, int)')  
