#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation](BoSSS_Foundation.md 'BoSSS.Foundation').[Basis](Basis.md 'BoSSS.Foundation.Basis')
## Basis.IsSubBasis(Basis) Method
Checks if this [Basis](Basis.md 'BoSSS.Foundation.Basis') is a sub-basis of another basis ([other](Basis_IsSubBasis_jCnpmWW0jDKMa0dooDpB1Q.md#BoSSS_Foundation_Basis_IsSubBasis(BoSSS_Foundation_Basis)_other 'BoSSS.Foundation.Basis.IsSubBasis(BoSSS.Foundation.Basis).other')).  
This is the case if, and only if, the [Polynomials](Basis_Polynomials.md 'BoSSS.Foundation.Basis.Polynomials')-array (lets say, of length N) of  
this object is equal to the "0 to N-1" subarray of [other](Basis_IsSubBasis_jCnpmWW0jDKMa0dooDpB1Q.md#BoSSS_Foundation_Basis_IsSubBasis(BoSSS_Foundation_Basis)_other 'BoSSS.Foundation.Basis.IsSubBasis(BoSSS.Foundation.Basis).other').  
The comparison of the array entries is done by using (see   
[Equals(object)](Polynomial_Equals_R+e2MhG13slD8hn8eWqsVg.md 'BoSSS.Foundation.Grid.Polynomial.Equals(object)')).  
```csharp
public virtual bool IsSubBasis(BoSSS.Foundation.Basis other);
```
#### Parameters
<a name='BoSSS_Foundation_Basis_IsSubBasis(BoSSS_Foundation_Basis)_other'></a>
`other` [Basis](Basis.md 'BoSSS.Foundation.Basis')  
  
#### Returns
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
