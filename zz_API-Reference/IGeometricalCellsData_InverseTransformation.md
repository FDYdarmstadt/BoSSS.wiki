#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Grid](BoSSS_Foundation_Grid.md 'BoSSS.Foundation.Grid').[IGeometricalCellsData](IGeometricalCellsData.md 'BoSSS.Foundation.Grid.IGeometricalCellsData')
## IGeometricalCellsData.InverseTransformation Property
Inverse matrices to [Transformation](IGeometricalCellsData_Transformation.md 'BoSSS.Foundation.Grid.IGeometricalCellsData.Transformation')
```csharp
ilPSP.MultidimensionalArray InverseTransformation { get; }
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
