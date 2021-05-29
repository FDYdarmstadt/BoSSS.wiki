#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Quadrature](BoSSS_Foundation_Quadrature.md 'BoSSS.Foundation.Quadrature').[IQuadRuleFactory&lt;TQuadRule&gt;](IQuadRuleFactory_TQuadRule_.md 'BoSSS.Foundation.Quadrature.IQuadRuleFactory&lt;TQuadRule&gt;')
## IQuadRuleFactory&lt;TQuadRule&gt;.GetQuadRuleSet(ExecutionMask, int) Method
Creates the quadrature rules for all elements (i.e., cell or edges)  
in [mask](IQuadRuleFactory_TQuadRule__GetQuadRuleSet_0Xkp4QWCevhP6NhryBc_bA.md#BoSSS_Foundation_Quadrature_IQuadRuleFactory_TQuadRule__GetQuadRuleSet(BoSSS_Foundation_Grid_ExecutionMask_int)_mask 'BoSSS.Foundation.Quadrature.IQuadRuleFactory&lt;TQuadRule&gt;.GetQuadRuleSet(BoSSS.Foundation.Grid.ExecutionMask, int).mask'). The used quadrature rules have an order  
of [order](IQuadRuleFactory_TQuadRule__GetQuadRuleSet_0Xkp4QWCevhP6NhryBc_bA.md#BoSSS_Foundation_Quadrature_IQuadRuleFactory_TQuadRule__GetQuadRuleSet(BoSSS_Foundation_Grid_ExecutionMask_int)_order 'BoSSS.Foundation.Quadrature.IQuadRuleFactory&lt;TQuadRule&gt;.GetQuadRuleSet(BoSSS.Foundation.Grid.ExecutionMask, int).order'). The chunks used as keys of the  
resulting dictionary are subsets of the chunks of  
[mask](IQuadRuleFactory_TQuadRule__GetQuadRuleSet_0Xkp4QWCevhP6NhryBc_bA.md#BoSSS_Foundation_Quadrature_IQuadRuleFactory_TQuadRule__GetQuadRuleSet(BoSSS_Foundation_Grid_ExecutionMask_int)_mask 'BoSSS.Foundation.Quadrature.IQuadRuleFactory&lt;TQuadRule&gt;.GetQuadRuleSet(BoSSS.Foundation.Grid.ExecutionMask, int).mask'). Depending on the implementation, the  
quadrature rule may or may not vary from cell to cell which implies  
that the chunks may or may not be equal to the chunks of  
[mask](IQuadRuleFactory_TQuadRule__GetQuadRuleSet_0Xkp4QWCevhP6NhryBc_bA.md#BoSSS_Foundation_Quadrature_IQuadRuleFactory_TQuadRule__GetQuadRuleSet(BoSSS_Foundation_Grid_ExecutionMask_int)_mask 'BoSSS.Foundation.Quadrature.IQuadRuleFactory&lt;TQuadRule&gt;.GetQuadRuleSet(BoSSS.Foundation.Grid.ExecutionMask, int).mask').  
```csharp
System.Collections.Generic.IEnumerable<BoSSS.Foundation.Quadrature.IChunkRulePair<TQuadRule>> GetQuadRuleSet(BoSSS.Foundation.Grid.ExecutionMask mask, int order);
```
#### Parameters
<a name='BoSSS_Foundation_Quadrature_IQuadRuleFactory_TQuadRule__GetQuadRuleSet(BoSSS_Foundation_Grid_ExecutionMask_int)_mask'></a>
`mask` [ExecutionMask](ExecutionMask.md 'BoSSS.Foundation.Grid.ExecutionMask')  
Mask containing the elements for which the quadrature rules are  
needed.  
  
<a name='BoSSS_Foundation_Quadrature_IQuadRuleFactory_TQuadRule__GetQuadRuleSet(BoSSS_Foundation_Grid_ExecutionMask_int)_order'></a>
`order` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
The desired order of the integration rules.  
  
#### Returns
[System.Collections.Generic.IEnumerable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')[BoSSS.Foundation.Quadrature.IChunkRulePair&lt;](IChunkRulePair_TQuadRule_.md 'BoSSS.Foundation.Quadrature.IChunkRulePair&lt;TQuadRule&gt;')[TQuadRule](IQuadRuleFactory_TQuadRule_.md#BoSSS_Foundation_Quadrature_IQuadRuleFactory_TQuadRule__TQuadRule 'BoSSS.Foundation.Quadrature.IQuadRuleFactory&lt;TQuadRule&gt;.TQuadRule')[&gt;](IChunkRulePair_TQuadRule_.md 'BoSSS.Foundation.Quadrature.IChunkRulePair&lt;TQuadRule&gt;')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')  
A mapping between chunks of elements and the integration rule  
proposed by the specific implementation.  
