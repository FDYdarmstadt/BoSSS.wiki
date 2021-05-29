#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Grid.Classic](BoSSS_Foundation_Grid_Classic.md 'BoSSS.Foundation.Grid.Classic').[GridData](GridData.md 'BoSSS.Foundation.Grid.Classic.GridData')
## GridData.Adapt(IEnumerable&lt;int&gt;, IEnumerable&lt;int[]&gt;, GridCorrelation) Method
Creates a new grid, which is an adaptive refinement (cell by cell) of this grid.  
```csharp
public BoSSS.Foundation.Grid.Classic.GridCommons Adapt(System.Collections.Generic.IEnumerable<int> cellsToRefine, System.Collections.Generic.IEnumerable<int[]> cellsToCoarse, out BoSSS.Foundation.Grid.Classic.GridCorrelation Old2New);
```
#### Parameters
<a name='BoSSS_Foundation_Grid_Classic_GridData_Adapt(System_Collections_Generic_IEnumerable_int__System_Collections_Generic_IEnumerable_int____BoSSS_Foundation_Grid_Classic_GridCorrelation)_cellsToRefine'></a>
`cellsToRefine` [System.Collections.Generic.IEnumerable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')  
All cells to be refined  
  
<a name='BoSSS_Foundation_Grid_Classic_GridData_Adapt(System_Collections_Generic_IEnumerable_int__System_Collections_Generic_IEnumerable_int____BoSSS_Foundation_Grid_Classic_GridCorrelation)_cellsToCoarse'></a>
`cellsToCoarse` [System.Collections.Generic.IEnumerable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')  
All coarsening clusters with their related cells.  
  
<a name='BoSSS_Foundation_Grid_Classic_GridData_Adapt(System_Collections_Generic_IEnumerable_int__System_Collections_Generic_IEnumerable_int____BoSSS_Foundation_Grid_Classic_GridCorrelation)_Old2New'></a>
`Old2New` [GridCorrelation](GridCorrelation.md 'BoSSS.Foundation.Grid.Classic.GridCorrelation')  
The correlation between the old and the new grid.  
  
#### Returns
[GridCommons](GridCommons.md 'BoSSS.Foundation.Grid.Classic.GridCommons')  
