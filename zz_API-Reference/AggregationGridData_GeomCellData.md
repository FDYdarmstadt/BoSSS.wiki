#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Grid.Aggregation](BoSSS_Foundation_Grid_Aggregation.md 'BoSSS.Foundation.Grid.Aggregation').[AggregationGridData](AggregationGridData.md 'BoSSS.Foundation.Grid.Aggregation.AggregationGridData')
## AggregationGridData.GeomCellData Class
Just a wrapper/proxy around the geometrical cell data ([iGeomCells](IGridData_iGeomCells.md 'BoSSS.Foundation.Grid.IGridData.iGeomCells'))   
of the parent grid ([ParentGrid](AggregationGridData_ParentGrid.md 'BoSSS.Foundation.Grid.Aggregation.AggregationGridData.ParentGrid')).  
```csharp
private class AggregationGridData.GeomCellData :
BoSSS.Foundation.Grid.IGeometricalCellsData
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; GeomCellData  

Implements [IGeometricalCellsData](IGeometricalCellsData.md 'BoSSS.Foundation.Grid.IGeometricalCellsData')  

| Methods | |
| :--- | :--- |
| [GetCenter(int)](AggregationGridData_GeomCellData_GetCenter_KE15C+8VRN19zCuQIxY6tw.md 'BoSSS.Foundation.Grid.Aggregation.AggregationGridData.GeomCellData.GetCenter(int)') | Center-of-gravity<br/> |
| [IsCellAffineLinear(int)](AggregationGridData_GeomCellData_IsCellAffineLinear_+VK5Ud7UduxzgK+54BK65w.md 'BoSSS.Foundation.Grid.Aggregation.AggregationGridData.GeomCellData.IsCellAffineLinear(int)') | Always false for aggregation grids, since they require the orthonormalization ([OrthonormalizationTrafo](BasisData_OrthonormalizationTrafo.md 'BoSSS.Foundation.Grid.BasisData.OrthonormalizationTrafo')) in each geometrical cell.<br/> |
