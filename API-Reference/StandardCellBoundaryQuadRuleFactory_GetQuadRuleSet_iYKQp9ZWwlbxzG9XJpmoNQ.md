#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Quadrature](BoSSS_Foundation_Quadrature.md 'BoSSS.Foundation.Quadrature').[StandardCellBoundaryQuadRuleFactory](StandardCellBoundaryQuadRuleFactory.md 'BoSSS.Foundation.Quadrature.StandardCellBoundaryQuadRuleFactory')
## StandardCellBoundaryQuadRuleFactory.GetQuadRuleSet(ExecutionMask, int) Method
Uses [Grid.RefElement.GetQuadratureRule](https://docs.microsoft.com/en-us/dotnet/api/Grid.RefElement.GetQuadratureRule 'Grid.RefElement.GetQuadratureRule') to create a quad rule  
(i.e., the quad rule is the same for all elements of  
[mask](StandardCellBoundaryQuadRuleFactory_GetQuadRuleSet_iYKQp9ZWwlbxzG9XJpmoNQ.md#BoSSS_Foundation_Quadrature_StandardCellBoundaryQuadRuleFactory_GetQuadRuleSet(BoSSS_Foundation_Grid_ExecutionMask_int)_mask 'BoSSS.Foundation.Quadrature.StandardCellBoundaryQuadRuleFactory.GetQuadRuleSet(BoSSS.Foundation.Grid.ExecutionMask, int).mask'))  
```csharp
public System.Collections.Generic.IEnumerable<BoSSS.Foundation.Quadrature.IChunkRulePair<BoSSS.Foundation.Quadrature.CellBoundaryQuadRule>> GetQuadRuleSet(BoSSS.Foundation.Grid.ExecutionMask mask, int order);
```
#### Parameters
<a name='BoSSS_Foundation_Quadrature_StandardCellBoundaryQuadRuleFactory_GetQuadRuleSet(BoSSS_Foundation_Grid_ExecutionMask_int)_mask'></a>
`mask` [ExecutionMask](ExecutionMask.md 'BoSSS.Foundation.Grid.ExecutionMask')  
[GetQuadRuleSet(ExecutionMask, int)](IQuadRuleFactory_TQuadRule__GetQuadRuleSet_0Xkp4QWCevhP6NhryBc_bA.md 'BoSSS.Foundation.Quadrature.IQuadRuleFactory&lt;TQuadRule&gt;.GetQuadRuleSet(BoSSS.Foundation.Grid.ExecutionMask, int)')
  
<a name='BoSSS_Foundation_Quadrature_StandardCellBoundaryQuadRuleFactory_GetQuadRuleSet(BoSSS_Foundation_Grid_ExecutionMask_int)_order'></a>
`order` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
[GetQuadRuleSet(ExecutionMask, int)](IQuadRuleFactory_TQuadRule__GetQuadRuleSet_0Xkp4QWCevhP6NhryBc_bA.md 'BoSSS.Foundation.Quadrature.IQuadRuleFactory&lt;TQuadRule&gt;.GetQuadRuleSet(BoSSS.Foundation.Grid.ExecutionMask, int)')
  
#### Returns
[System.Collections.Generic.IEnumerable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')[BoSSS.Foundation.Quadrature.IChunkRulePair&lt;](IChunkRulePair_TQuadRule_.md 'BoSSS.Foundation.Quadrature.IChunkRulePair&lt;TQuadRule&gt;')[CellBoundaryQuadRule](CellBoundaryQuadRule.md 'BoSSS.Foundation.Quadrature.CellBoundaryQuadRule')[&gt;](IChunkRulePair_TQuadRule_.md 'BoSSS.Foundation.Quadrature.IChunkRulePair&lt;TQuadRule&gt;')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')  
[Grid.RefElement.GetQuadratureRule](https://docs.microsoft.com/en-us/dotnet/api/Grid.RefElement.GetQuadratureRule 'Grid.RefElement.GetQuadratureRule')

Implements [GetQuadRuleSet(ExecutionMask, int)](IQuadRuleFactory_TQuadRule__GetQuadRuleSet_0Xkp4QWCevhP6NhryBc_bA.md 'BoSSS.Foundation.Quadrature.IQuadRuleFactory&lt;TQuadRule&gt;.GetQuadRuleSet(BoSSS.Foundation.Grid.ExecutionMask, int)')  
