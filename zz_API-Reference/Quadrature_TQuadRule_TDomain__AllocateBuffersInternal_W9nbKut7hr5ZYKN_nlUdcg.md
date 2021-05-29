#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Quadrature](BoSSS_Foundation_Quadrature.md 'BoSSS.Foundation.Quadrature').[Quadrature&lt;TQuadRule,TDomain&gt;](Quadrature_TQuadRule_TDomain_.md 'BoSSS.Foundation.Quadrature.Quadrature&lt;TQuadRule,TDomain&gt;')
## Quadrature&lt;TQuadRule,TDomain&gt;.AllocateBuffersInternal(int, NodeSet) Method
2nd phase of quadrature: allocation of memory for   
the [Evaluate(int, int, TQuadRule, MultidimensionalArray)](Quadrature_TQuadRule_TDomain__Evaluate_pnmIgo4GOh6U9xc4pTMQwQ.md 'BoSSS.Foundation.Quadrature.Quadrature&lt;TQuadRule,TDomain&gt;.Evaluate(int, int, TQuadRule, ilPSP.MultidimensionalArray)')-method;  
Called whenever the node set or the number of cells per evaluation is changed;  
```csharp
protected virtual void AllocateBuffersInternal(int NoOfItems, BoSSS.Foundation.NodeSet ruleNodes);
```
#### Parameters
<a name='BoSSS_Foundation_Quadrature_Quadrature_TQuadRule_TDomain__AllocateBuffersInternal(int_BoSSS_Foundation_NodeSet)_NoOfItems'></a>
`NoOfItems` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
number of edges or cells to integrate
  
<a name='BoSSS_Foundation_Quadrature_Quadrature_TQuadRule_TDomain__AllocateBuffersInternal(int_BoSSS_Foundation_NodeSet)_ruleNodes'></a>
`ruleNodes` [NodeSet](NodeSet.md 'BoSSS.Foundation.NodeSet')  
quadrature rule nodes
  
