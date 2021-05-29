#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Grid.Aggregation](BoSSS_Foundation_Grid_Aggregation.md 'BoSSS.Foundation.Grid.Aggregation').[AggregationGridData](AggregationGridData.md 'BoSSS.Foundation.Grid.Aggregation.AggregationGridData').[GeomCellData](AggregationGridData_GeomCellData.md 'BoSSS.Foundation.Grid.Aggregation.AggregationGridData.GeomCellData')
## AggregationGridData.GeomCellData.IsCellAffineLinear(int) Method
Always false for aggregation grids, since they require the orthonormalization ([OrthonormalizationTrafo](BasisData_OrthonormalizationTrafo.md 'BoSSS.Foundation.Grid.BasisData.OrthonormalizationTrafo')) in each geometrical cell.  
```csharp
public bool IsCellAffineLinear(int j);
```
#### Parameters
<a name='BoSSS_Foundation_Grid_Aggregation_AggregationGridData_GeomCellData_IsCellAffineLinear(int)_j'></a>
`j` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
Geometric cell index  
  
#### Returns
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
always false  

Implements [IsCellAffineLinear(int)](IGeometricalCellsData_IsCellAffineLinear_ce62DlR9MoaHXE5BsrZOdw.md 'BoSSS.Foundation.Grid.IGeometricalCellsData.IsCellAffineLinear(int)')  
