#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Grid.Aggregation](BoSSS_Foundation_Grid_Aggregation.md 'BoSSS.Foundation.Grid.Aggregation').[AggregationGridData](AggregationGridData.md 'BoSSS.Foundation.Grid.Aggregation.AggregationGridData')
## AggregationGridData._BasisData Class
```csharp
private class AggregationGridData._BasisData : BoSSS.Foundation.Grid.BasisData
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; [BasisData](BasisData.md 'BoSSS.Foundation.Grid.BasisData') &#129106; _BasisData  

| Fields | |
| :--- | :--- |
| [Injectors](AggregationGridData__BasisData_Injectors.md 'BoSSS.Foundation.Grid.Aggregation.AggregationGridData._BasisData.Injectors') | injectors to upper level<br/>- outer array index: aggregation cell index<br/>For each multidimensional array:<br/>- 1st index: enumeration of parts of upper level<br/>- 2nd index: row index<br/>- 3rd index: column index<br/> |
| [InjectorsBaseReady](AggregationGridData__BasisData_InjectorsBaseReady.md 'BoSSS.Foundation.Grid.Aggregation.AggregationGridData._BasisData.InjectorsBaseReady') | Defines which entries of [BoSSS.Foundation.Grid.Aggregation.AggregationGridData._BasisData.InjectorsBase](https://docs.microsoft.com/en-us/dotnet/api/BoSSS.Foundation.Grid.Aggregation.AggregationGridData._BasisData.InjectorsBase 'BoSSS.Foundation.Grid.Aggregation.AggregationGridData._BasisData.InjectorsBase') contain valid values.<br/>- index: correlates with 1st index of [BoSSS.Foundation.Grid.Aggregation.AggregationGridData._BasisData.InjectorsBase](https://docs.microsoft.com/en-us/dotnet/api/BoSSS.Foundation.Grid.Aggregation.AggregationGridData._BasisData.InjectorsBase 'BoSSS.Foundation.Grid.Aggregation.AggregationGridData._BasisData.InjectorsBase') |

| Methods | |
| :--- | :--- |
| [BuildInjector_Lv1(Basis, int, MultidimensionalArray, bool[], int, int[][], int[][])](AggregationGridData__BasisData_BuildInjector_Lv1_oG2csTXa3hcCYp2LSlgGZA.md 'BoSSS.Foundation.Grid.Aggregation.AggregationGridData._BasisData.BuildInjector_Lv1(BoSSS.Foundation.Basis, int, ilPSP.MultidimensionalArray, bool[], int, int[][], int[][])') | computes the injector for multigrid level 1<br/> |
| [BuildInjector_Lv2andup(Basis, int, MultidimensionalArray, bool[], int, int[][], int[][])](AggregationGridData__BasisData_BuildInjector_Lv2andup_KRUfs052+mDhVUfnFC2vMQ.md 'BoSSS.Foundation.Grid.Aggregation.AggregationGridData._BasisData.BuildInjector_Lv2andup(BoSSS.Foundation.Basis, int, ilPSP.MultidimensionalArray, bool[], int, int[][], int[][])') | computes the injector for multigrid level 2 and higher <br/> |
| [Compute_OrthonormalizationTrafo(int, int, int)](AggregationGridData__BasisData_Compute_OrthonormalizationTrafo_c1G6qWpYUuWNjUGlExX_Fg.md 'BoSSS.Foundation.Grid.Aggregation.AggregationGridData._BasisData.Compute_OrthonormalizationTrafo(int, int, int)') |  |
