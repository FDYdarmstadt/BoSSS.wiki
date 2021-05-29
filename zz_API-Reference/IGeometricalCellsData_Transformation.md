#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Grid](BoSSS_Foundation_Grid.md 'BoSSS.Foundation.Grid').[IGeometricalCellsData](IGeometricalCellsData.md 'BoSSS.Foundation.Grid.IGeometricalCellsData')
## IGeometricalCellsData.Transformation Property
For all affine-linear cells, the   
linear part of the affine-linear transformation  
from the local coordinate   
system of some cell to  
the global coordinate system, or Jacobi-matrix.  
```csharp
ilPSP.MultidimensionalArray Transformation { get; }
```
#### Property Value
[ilPSP.MultidimensionalArray](https://docs.microsoft.com/en-us/dotnet/api/ilPSP.MultidimensionalArray 'ilPSP.MultidimensionalArray')
### Remarks
Indices are defined as follows:  
<list type="bullet">
  <item>1st index: local cell index (locally updated and external cells);</item>
  <item>2nd index: matrix row index;</item>
  <item>3rd index: matrix column index;</item>
</list>
