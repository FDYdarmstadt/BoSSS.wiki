#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Grid](BoSSS_Foundation_Grid.md 'BoSSS.Foundation.Grid').[IGeometricalCellsData](IGeometricalCellsData.md 'BoSSS.Foundation.Grid.IGeometricalCellsData')
## IGeometricalCellsData.JacobiDet Property
For affine-linear cells,  
the absolute value of the (Jacobi) determinant of the   
transformation from local cell coordinate system to global  
coordinate system.  
(see [EvaluateJacobian(NodeSet, int, int, MultidimensionalArray)](https://docs.microsoft.com/en-us/dotnet/api/EvaluateJacobian#EvaluateJacobian_NodeSet, int, int, MultidimensionalArray_ 'EvaluateJacobian(NodeSet, int, int, MultidimensionalArray)')  
1st index: local cell index;  
```csharp
ilPSP.MultidimensionalArray JacobiDet { get; }
```
#### Property Value
[ilPSP.MultidimensionalArray](https://docs.microsoft.com/en-us/dotnet/api/ilPSP.MultidimensionalArray 'ilPSP.MultidimensionalArray')
