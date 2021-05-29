#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Quadrature](BoSSS_Foundation_Quadrature.md 'BoSSS.Foundation.Quadrature').[CellBoundaryQuadrature&lt;TQuadRule&gt;](CellBoundaryQuadrature_TQuadRule_.md 'BoSSS.Foundation.Quadrature.CellBoundaryQuadrature&lt;TQuadRule&gt;')
## CellBoundaryQuadrature&lt;TQuadRule&gt;.GetScalingsForNonlinElements(int, int) Method
integration metrics for non-linear mapped cells  
```csharp
protected override ilPSP.MultidimensionalArray GetScalingsForNonlinElements(int i0, int L);
```
#### Parameters
<a name='BoSSS_Foundation_Quadrature_CellBoundaryQuadrature_TQuadRule__GetScalingsForNonlinElements(int_int)_i0'></a>
`i0` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
<a name='BoSSS_Foundation_Quadrature_CellBoundaryQuadrature_TQuadRule__GetScalingsForNonlinElements(int_int)_L'></a>
`L` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
#### Returns
[ilPSP.MultidimensionalArray](https://docs.microsoft.com/en-us/dotnet/api/ilPSP.MultidimensionalArray 'ilPSP.MultidimensionalArray')  
- 1st index: cell  
- 2nd index: quadrature node  
