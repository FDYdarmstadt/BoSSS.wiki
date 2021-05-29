#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation](BoSSS_Foundation.md 'BoSSS.Foundation').[Basis](Basis.md 'BoSSS.Foundation.Basis')
## Basis.EdgeEval(NodeSet, int, int) Method
Evaluates all polynomials in this basis (see [Polynomials](Basis_Polynomials.md 'BoSSS.Foundation.Basis.Polynomials')) at specified edges.  
```csharp
public virtual System.Tuple<ilPSP.MultidimensionalArray,ilPSP.MultidimensionalArray> EdgeEval(BoSSS.Foundation.NodeSet nodes, int e0, int Len);
```
#### Parameters
<a name='BoSSS_Foundation_Basis_EdgeEval(BoSSS_Foundation_NodeSet_int_int)_nodes'></a>
`nodes` [NodeSet](NodeSet.md 'BoSSS.Foundation.NodeSet')  
  
<a name='BoSSS_Foundation_Basis_EdgeEval(BoSSS_Foundation_NodeSet_int_int)_e0'></a>
`e0` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
index of first edge to evaluate
  
<a name='BoSSS_Foundation_Basis_EdgeEval(BoSSS_Foundation_NodeSet_int_int)_Len'></a>
`Len` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
number of edges to evaluate
  
#### Returns
[System.Tuple&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Tuple-2 'System.Tuple`2')[ilPSP.MultidimensionalArray](https://docs.microsoft.com/en-us/dotnet/api/ilPSP.MultidimensionalArray 'ilPSP.MultidimensionalArray')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Tuple-2 'System.Tuple`2')[ilPSP.MultidimensionalArray](https://docs.microsoft.com/en-us/dotnet/api/ilPSP.MultidimensionalArray 'ilPSP.MultidimensionalArray')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Tuple-2 'System.Tuple`2')  
<list type="bullet">
  <item>1st index: cell index</item>
  <item>2nd index: node index</item>
  <item>3rd index: polynomial index</item>
</list>
