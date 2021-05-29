#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation](BoSSS_Foundation.md 'BoSSS.Foundation').[IEquationComponentCoefficient](IEquationComponentCoefficient.md 'BoSSS.Foundation.IEquationComponentCoefficient')
## IEquationComponentCoefficient.CoefficientUpdate(CoefficientSet, int[], int) Method
Passes various coefficients to the equation component.  
```csharp
void CoefficientUpdate(BoSSS.Foundation.CoefficientSet cs, int[] DomainDGdeg, int TestDGdeg);
```
#### Parameters
<a name='BoSSS_Foundation_IEquationComponentCoefficient_CoefficientUpdate(BoSSS_Foundation_CoefficientSet_int___int)_cs'></a>
`cs` [CoefficientSet](CoefficientSet.md 'BoSSS.Foundation.CoefficientSet')  
  
<a name='BoSSS_Foundation_IEquationComponentCoefficient_CoefficientUpdate(BoSSS_Foundation_CoefficientSet_int___int)_DomainDGdeg'></a>
`DomainDGdeg` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
DG polynomial order of trial/domain variables/arguments; ordering corresponds with [ArgumentOrdering](IEquationComponent_ArgumentOrdering.md 'BoSSS.Foundation.IEquationComponent.ArgumentOrdering');  
  
<a name='BoSSS_Foundation_IEquationComponentCoefficient_CoefficientUpdate(BoSSS_Foundation_CoefficientSet_int___int)_TestDGdeg'></a>
`TestDGdeg` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
DG polynomial degree of test/codomain variable  
  
