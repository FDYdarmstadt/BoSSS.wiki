#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Grid.Classic](BoSSS_Foundation_Grid_Classic.md 'BoSSS.Foundation.Grid.Classic').[GridData](GridData.md 'BoSSS.Foundation.Grid.Classic.GridData').[CellData](GridData_CellData.md 'BoSSS.Foundation.Grid.Classic.GridData.CellData')
## GridData.CellData.JacobiDet Property
For affine-linear cells,  
the absolute value of the (Jacobi) determinant of the   
transformation from local cell coordinate system to global  
coordinate system.  
(see [BoSSS.Foundation.Grid.Classic.GridData.EvaluateJacobian(BoSSS.Foundation.NodeSet,System.Int32,System.Int32,ilPSP.MultidimensionalArray)](https://docs.microsoft.com/en-us/dotnet/api/BoSSS.Foundation.Grid.Classic.GridData.EvaluateJacobian#BoSSS_Foundation_Grid_Classic_GridData_EvaluateJacobian_BoSSS_Foundation_NodeSet,System_Int32,System_Int32,ilPSP_MultidimensionalArray_ 'BoSSS.Foundation.Grid.Classic.GridData.EvaluateJacobian(BoSSS.Foundation.NodeSet,System.Int32,System.Int32,ilPSP.MultidimensionalArray)')  
1st index: local cell index;  
```csharp
public ilPSP.MultidimensionalArray JacobiDet { get; set; }
```
#### Property Value
[ilPSP.MultidimensionalArray](https://docs.microsoft.com/en-us/dotnet/api/ilPSP.MultidimensionalArray 'ilPSP.MultidimensionalArray')

Implements [JacobiDet](IGeometricalCellsData_JacobiDet.md 'BoSSS.Foundation.Grid.IGeometricalCellsData.JacobiDet')  
