#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation](BoSSS_Foundation.md 'BoSSS.Foundation').[Basis](Basis.md 'BoSSS.Foundation.Basis')
## Basis.Evaluate(NodeSet) Method
Evaluates all polynomials in reference space  
in this basis (see [Polynomials](Basis_Polynomials.md 'BoSSS.Foundation.Basis.Polynomials'));  
```csharp
public virtual ilPSP.MultidimensionalArray Evaluate(BoSSS.Foundation.NodeSet Ns);
```
#### Parameters
<a name='BoSSS_Foundation_Basis_Evaluate(BoSSS_Foundation_NodeSet)_Ns'></a>
`Ns` [NodeSet](NodeSet.md 'BoSSS.Foundation.NodeSet')  
  
#### Returns
[ilPSP.MultidimensionalArray](https://docs.microsoft.com/en-us/dotnet/api/ilPSP.MultidimensionalArray 'ilPSP.MultidimensionalArray')  
<list type="bullet">
  <item>1st index: node index</item>
  <item>2nd index: polynomial index</item>
</list>
