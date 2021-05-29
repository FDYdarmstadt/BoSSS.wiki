#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation](BoSSS_Foundation.md 'BoSSS.Foundation').[Basis](Basis.md 'BoSSS.Foundation.Basis')
## Basis.EvaluateGradient(NodeSet) Method
Evaluates the gradient of all polynomials in reference space in this basis (see [Polynomials](Basis_Polynomials.md 'BoSSS.Foundation.Basis.Polynomials'));  
```csharp
public ilPSP.MultidimensionalArray EvaluateGradient(BoSSS.Foundation.NodeSet Ns);
```
#### Parameters
<a name='BoSSS_Foundation_Basis_EvaluateGradient(BoSSS_Foundation_NodeSet)_Ns'></a>
`Ns` [NodeSet](NodeSet.md 'BoSSS.Foundation.NodeSet')  
  
#### Returns
[ilPSP.MultidimensionalArray](https://docs.microsoft.com/en-us/dotnet/api/ilPSP.MultidimensionalArray 'ilPSP.MultidimensionalArray')  
<list type="bullet">
  <item>1st index: node index</item>
  <item>2nd index: polynomial index</item>
  <item>3rd index: spatial dimension</item>
</list>
