#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Quadrature](BoSSS_Foundation_Quadrature.md 'BoSSS.Foundation.Quadrature').[CellBoundaryQuadrature&lt;TQuadRule&gt;](CellBoundaryQuadrature_TQuadRule_.md 'BoSSS.Foundation.Quadrature.CellBoundaryQuadrature&lt;TQuadRule&gt;')
## CellBoundaryQuadrature&lt;TQuadRule&gt;.AllocateBuffersInternal(int, NodeSet) Method
2nd phase of quadrature: allocation of memory for   
the [Evaluate(int, int, TQuadRule, MultidimensionalArray)](Quadrature_TQuadRule_TDomain__Evaluate_pnmIgo4GOh6U9xc4pTMQwQ.md 'BoSSS.Foundation.Quadrature.Quadrature&lt;TQuadRule,TDomain&gt;.Evaluate(int, int, TQuadRule, ilPSP.MultidimensionalArray)')-method;  
Called whenever the node set or the number of cells per evaluation is changed;  
```csharp
protected override void AllocateBuffersInternal(int NoOfItems, BoSSS.Foundation.NodeSet rule);
```
#### Parameters
<a name='BoSSS_Foundation_Quadrature_CellBoundaryQuadrature_TQuadRule__AllocateBuffersInternal(int_BoSSS_Foundation_NodeSet)_NoOfItems'></a>
`NoOfItems` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
number of edges or cells to integrate
  
<a name='BoSSS_Foundation_Quadrature_CellBoundaryQuadrature_TQuadRule__AllocateBuffersInternal(int_BoSSS_Foundation_NodeSet)_rule'></a>
`rule` [NodeSet](NodeSet.md 'BoSSS.Foundation.NodeSet')  
The quadrature rule applied to each item
  
