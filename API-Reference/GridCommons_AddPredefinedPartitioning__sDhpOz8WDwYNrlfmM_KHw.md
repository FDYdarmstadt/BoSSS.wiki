#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Grid.Classic](BoSSS_Foundation_Grid_Classic.md 'BoSSS.Foundation.Grid.Classic').[GridCommons](GridCommons.md 'BoSSS.Foundation.Grid.Classic.GridCommons')
## GridCommons.AddPredefinedPartitioning(string, Func&lt;double[],int&gt;) Method
Adds a predefined partitioning to the grid. Here, the partitioning  
can be based on geometrical information in the form of cell centers  
```csharp
public void AddPredefinedPartitioning(string id, System.Func<double[],int> PartFunc);
```
#### Parameters
<a name='BoSSS_Foundation_Grid_Classic_GridCommons_AddPredefinedPartitioning(string_System_Func_double___int_)_id'></a>
`id` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
  
<a name='BoSSS_Foundation_Grid_Classic_GridCommons_AddPredefinedPartitioning(string_System_Func_double___int_)_PartFunc'></a>
`PartFunc` [System.Func&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')[System.Double](https://docs.microsoft.com/en-us/dotnet/api/System.Double 'System.Double')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')  
A function, which maps the center-of-gravity of each cell to a  
MPI-rank  
  
