#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Grid](BoSSS_Foundation_Grid.md 'BoSSS.Foundation.Grid').[BasisData](BasisData.md 'BoSSS.Foundation.Grid.BasisData')
## BasisData.GetOrthonormalPolynomials2ndDeriv(int) Method
Returns the 2nd derivatives of the orthonormal approximation polynomials,   
i.e. \f$ \nabla_{\vec{\xi}} \phi_n \f$ up to a specific degree.  
```csharp
public BoSSS.Foundation.Grid.PolynomialList[,,] GetOrthonormalPolynomials2ndDeriv(int Degree);
```
#### Parameters
<a name='BoSSS_Foundation_Grid_BasisData_GetOrthonormalPolynomials2ndDeriv(int)_Degree'></a>
`Degree` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
#### Returns
[PolynomialList](PolynomialList.md 'BoSSS.Foundation.Grid.PolynomialList')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
- 1st index: reference element, correlates with [RefElements](IGeometricalCellsData_RefElements.md 'BoSSS.Foundation.Grid.IGeometricalCellsData.RefElements')  
- 2nd index: spatial direction of first derivative  
- 3rd index: spatial direction of second derivative  
