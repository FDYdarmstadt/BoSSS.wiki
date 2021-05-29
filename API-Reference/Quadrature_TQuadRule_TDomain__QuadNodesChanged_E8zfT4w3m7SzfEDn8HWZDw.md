#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Quadrature](BoSSS_Foundation_Quadrature.md 'BoSSS.Foundation.Quadrature').[Quadrature&lt;TQuadRule,TDomain&gt;](Quadrature_TQuadRule_TDomain_.md 'BoSSS.Foundation.Quadrature.Quadrature&lt;TQuadRule,TDomain&gt;')
## Quadrature&lt;TQuadRule,TDomain&gt;.QuadNodesChanged(NodeSet) Method
1st Phase of quadrature: preparation of nodes;  
This method will be called whenever a new   
node set family was locked, i.e. whenever the set of quadrature nodes is changed.  
```csharp
protected virtual void QuadNodesChanged(BoSSS.Foundation.NodeSet newNodes);
```
#### Parameters
<a name='BoSSS_Foundation_Quadrature_Quadrature_TQuadRule_TDomain__QuadNodesChanged(BoSSS_Foundation_NodeSet)_newNodes'></a>
`newNodes` [NodeSet](NodeSet.md 'BoSSS.Foundation.NodeSet')  
  
