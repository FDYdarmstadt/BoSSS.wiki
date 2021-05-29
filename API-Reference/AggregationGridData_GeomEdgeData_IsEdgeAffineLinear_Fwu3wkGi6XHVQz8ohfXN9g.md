#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Grid.Aggregation](BoSSS_Foundation_Grid_Aggregation.md 'BoSSS.Foundation.Grid.Aggregation').[AggregationGridData](AggregationGridData.md 'BoSSS.Foundation.Grid.Aggregation.AggregationGridData').[GeomEdgeData](AggregationGridData_GeomEdgeData.md 'BoSSS.Foundation.Grid.Aggregation.AggregationGridData.GeomEdgeData')
## AggregationGridData.GeomEdgeData.IsEdgeAffineLinear(int) Method
Always false for aggregation grids, since they require the orthonormalization ([OrthonormalizationTrafo](BasisData_OrthonormalizationTrafo.md 'BoSSS.Foundation.Grid.BasisData.OrthonormalizationTrafo')) in each geometrical cell.  
```csharp
public bool IsEdgeAffineLinear(int e);
```
#### Parameters
<a name='BoSSS_Foundation_Grid_Aggregation_AggregationGridData_GeomEdgeData_IsEdgeAffineLinear(int)_e'></a>
`e` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
Geometric edge index  
  
#### Returns
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
always false  

Implements [IsEdgeAffineLinear(int)](IGeometricalEdgeData_IsEdgeAffineLinear_GDQ8rv_w1nZEmyG_IHuLDA.md 'BoSSS.Foundation.Grid.IGeometricalEdgeData.IsEdgeAffineLinear(int)')  
