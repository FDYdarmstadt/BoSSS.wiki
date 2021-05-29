#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Grid.Classic](BoSSS_Foundation_Grid_Classic.md 'BoSSS.Foundation.Grid.Classic').[GridData](GridData.md 'BoSSS.Foundation.Grid.Classic.GridData').[CellData](GridData_CellData.md 'BoSSS.Foundation.Grid.Classic.GridData.CellData')
## GridData.CellData.Transformation Property
For all affine-linear cells, the   
linear part of the affine-linear transformation  
from the local coordinate   
system of some cell to  
the global coordinate system, or Jacobi-matrix.  
```csharp
public ilPSP.MultidimensionalArray Transformation { get; set; }
```
#### Property Value
[ilPSP.MultidimensionalArray](https://docs.microsoft.com/en-us/dotnet/api/ilPSP.MultidimensionalArray 'ilPSP.MultidimensionalArray')

Implements [Transformation](IGeometricalCellsData_Transformation.md 'BoSSS.Foundation.Grid.IGeometricalCellsData.Transformation')  
### Remarks
Indices are defined as follows:  
<list type="bullet">
  <item>1st index: local cell index (locally updated and external cells);</item>
  <item>2nd index: matrix row index;</item>
  <item>3rd index: matrix column index;</item>
</list>
