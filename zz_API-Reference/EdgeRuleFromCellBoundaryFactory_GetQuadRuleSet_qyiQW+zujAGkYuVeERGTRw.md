#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Quadrature](BoSSS_Foundation_Quadrature.md 'BoSSS.Foundation.Quadrature').[EdgeRuleFromCellBoundaryFactory](EdgeRuleFromCellBoundaryFactory.md 'BoSSS.Foundation.Quadrature.EdgeRuleFromCellBoundaryFactory')
## EdgeRuleFromCellBoundaryFactory.GetQuadRuleSet(ExecutionMask, int) Method
produces an edge quadrature rule  
```csharp
public System.Collections.Generic.IEnumerable<BoSSS.Foundation.Quadrature.IChunkRulePair<BoSSS.Foundation.Quadrature.QuadRule>> GetQuadRuleSet(BoSSS.Foundation.Grid.ExecutionMask mask, int order);
```
#### Parameters
<a name='BoSSS_Foundation_Quadrature_EdgeRuleFromCellBoundaryFactory_GetQuadRuleSet(BoSSS_Foundation_Grid_ExecutionMask_int)_mask'></a>
`mask` [ExecutionMask](ExecutionMask.md 'BoSSS.Foundation.Grid.ExecutionMask')  
an edge mask
  
<a name='BoSSS_Foundation_Quadrature_EdgeRuleFromCellBoundaryFactory_GetQuadRuleSet(BoSSS_Foundation_Grid_ExecutionMask_int)_order'></a>
`order` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
desired order
  
#### Returns
[System.Collections.Generic.IEnumerable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')[BoSSS.Foundation.Quadrature.IChunkRulePair&lt;](IChunkRulePair_TQuadRule_.md 'BoSSS.Foundation.Quadrature.IChunkRulePair&lt;TQuadRule&gt;')[QuadRule](QuadRule.md 'BoSSS.Foundation.Quadrature.QuadRule')[&gt;](IChunkRulePair_TQuadRule_.md 'BoSSS.Foundation.Quadrature.IChunkRulePair&lt;TQuadRule&gt;')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')  

Implements [GetQuadRuleSet(ExecutionMask, int)](IQuadRuleFactory_TQuadRule__GetQuadRuleSet_0Xkp4QWCevhP6NhryBc_bA.md 'BoSSS.Foundation.Quadrature.IQuadRuleFactory&lt;TQuadRule&gt;.GetQuadRuleSet(BoSSS.Foundation.Grid.ExecutionMask, int)')  
