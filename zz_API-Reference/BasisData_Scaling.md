#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Grid](BoSSS_Foundation_Grid.md 'BoSSS.Foundation.Grid').[BasisData](BasisData.md 'BoSSS.Foundation.Grid.BasisData')
## BasisData.Scaling Property
For a cell <i>K<sub>j</sub></i>, with an affine-linear  
transformation to the reference cell, the basis polynomials are  
scaled by the factor [Scaling](BasisData_Scaling.md 'BoSSS.Foundation.Grid.BasisData.Scaling')[<i>
  <sub>j</sub>
</i>]  
in order to preserve orthonormality under the transformation.  
```csharp
public ilPSP.MultidimensionalArray Scaling { get; set; }
```
#### Property Value
[ilPSP.MultidimensionalArray](https://docs.microsoft.com/en-us/dotnet/api/ilPSP.MultidimensionalArray 'ilPSP.MultidimensionalArray')
### Remarks
index: cell index.  
