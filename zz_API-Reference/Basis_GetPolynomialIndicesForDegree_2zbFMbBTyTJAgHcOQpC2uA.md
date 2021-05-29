#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation](BoSSS_Foundation.md 'BoSSS.Foundation').[Basis](Basis.md 'BoSSS.Foundation.Basis')
## Basis.GetPolynomialIndicesForDegree(int, int) Method
Returns at list of indices into [Polynomials](Basis_Polynomials.md 'BoSSS.Foundation.Basis.Polynomials')[$iKref], where  
$iKref ist the reference element index for cell [jCell](Basis_GetPolynomialIndicesForDegree_2zbFMbBTyTJAgHcOQpC2uA.md#BoSSS_Foundation_Basis_GetPolynomialIndicesForDegree(int_int)_jCell 'BoSSS.Foundation.Basis.GetPolynomialIndicesForDegree(int, int).jCell').  
In particular, returns the indices of all polynomials with the given  
[degree](Basis_GetPolynomialIndicesForDegree_2zbFMbBTyTJAgHcOQpC2uA.md#BoSSS_Foundation_Basis_GetPolynomialIndicesForDegree(int_int)_degree 'BoSSS.Foundation.Basis.GetPolynomialIndicesForDegree(int, int).degree').  
```csharp
public System.Collections.Generic.IEnumerable<int> GetPolynomialIndicesForDegree(int jCell, int degree);
```
#### Parameters
<a name='BoSSS_Foundation_Basis_GetPolynomialIndicesForDegree(int_int)_jCell'></a>
`jCell` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
<a name='BoSSS_Foundation_Basis_GetPolynomialIndicesForDegree(int_int)_degree'></a>
`degree` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
#### Returns
[System.Collections.Generic.IEnumerable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')  
