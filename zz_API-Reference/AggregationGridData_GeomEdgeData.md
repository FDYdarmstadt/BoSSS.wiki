#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Grid.Aggregation](BoSSS_Foundation_Grid_Aggregation.md 'BoSSS.Foundation.Grid.Aggregation').[AggregationGridData](AggregationGridData.md 'BoSSS.Foundation.Grid.Aggregation.AggregationGridData')
## AggregationGridData.GeomEdgeData Class
Just a wrapper/proxy around the geometrical edge data ([iGeomEdges](IGridData_iGeomEdges.md 'BoSSS.Foundation.Grid.IGridData.iGeomEdges'))   
of the parent grid ([ParentGrid](AggregationGridData_ParentGrid.md 'BoSSS.Foundation.Grid.Aggregation.AggregationGridData.ParentGrid')).  
```csharp
private class AggregationGridData.GeomEdgeData :
BoSSS.Foundation.Grid.IGeometricalEdgeData
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; GeomEdgeData  

Implements [IGeometricalEdgeData](IGeometricalEdgeData.md 'BoSSS.Foundation.Grid.IGeometricalEdgeData')  

| Methods | |
| :--- | :--- |
| [IsEdgeAffineLinear(int)](AggregationGridData_GeomEdgeData_IsEdgeAffineLinear_Fwu3wkGi6XHVQz8ohfXN9g.md 'BoSSS.Foundation.Grid.Aggregation.AggregationGridData.GeomEdgeData.IsEdgeAffineLinear(int)') | Always false for aggregation grids, since they require the orthonormalization ([OrthonormalizationTrafo](BasisData_OrthonormalizationTrafo.md 'BoSSS.Foundation.Grid.BasisData.OrthonormalizationTrafo')) in each geometrical cell.<br/> |
