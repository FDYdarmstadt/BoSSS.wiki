#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Grid.Classic](BoSSS_Foundation_Grid_Classic.md 'BoSSS.Foundation.Grid.Classic').[GridData](GridData.md 'BoSSS.Foundation.Grid.Classic.GridData').[CellData](GridData_CellData.md 'BoSSS.Foundation.Grid.Classic.GridData.CellData')
## GridData.CellData.CellCenter Field
For all affine-linear cells, the   
affine part of the affine-linear transformation  
from the local coordinate   
system of some cell to  
the global coordinate system, or the cell-center.  
```csharp
public MultidimensionalArray CellCenter;
```
#### Field Value
[ilPSP.MultidimensionalArray](https://docs.microsoft.com/en-us/dotnet/api/ilPSP.MultidimensionalArray 'ilPSP.MultidimensionalArray')
### Remarks
Indices are defined as follows:  
<list type="bullet">
  <item>1st index: local cell index (locally updated and external cells);</item>
  <item>2nd index: spatial dimension</item>
</list>
