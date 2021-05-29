#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Grid.Classic](BoSSS_Foundation_Grid_Classic.md 'BoSSS.Foundation.Grid.Classic').[GridData](GridData.md 'BoSSS.Foundation.Grid.Classic.GridData')
## GridData.GetBoundaryCellsAndProcessToSend(Cell[][]) Method
Creates a dict. where the first entry is the process to be send to and the second entry is a tuple with the global cell index and the cell data of all process boundary cells of the current process.  
```csharp
private System.Collections.Generic.Dictionary<int,System.Collections.Generic.List<System.Tuple<long,BoSSS.Foundation.Grid.Classic.Cell[]>>> GetBoundaryCellsAndProcessToSend(BoSSS.Foundation.Grid.Classic.Cell[][] Cells);
```
#### Parameters
<a name='BoSSS_Foundation_Grid_Classic_GridData_GetBoundaryCellsAndProcessToSend(BoSSS_Foundation_Grid_Classic_Cell____)_Cells'></a>
`Cells` [Cell](Cell.md 'BoSSS.Foundation.Grid.Classic.Cell')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
  
#### Returns
[System.Collections.Generic.Dictionary&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.Dictionary-2 'System.Collections.Generic.Dictionary`2')[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.Dictionary-2 'System.Collections.Generic.Dictionary`2')[System.Collections.Generic.List&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.List-1 'System.Collections.Generic.List`1')[System.Tuple&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Tuple-2 'System.Tuple`2')[System.Int64](https://docs.microsoft.com/en-us/dotnet/api/System.Int64 'System.Int64')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Tuple-2 'System.Tuple`2')[Cell](Cell.md 'BoSSS.Foundation.Grid.Classic.Cell')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Tuple-2 'System.Tuple`2')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.List-1 'System.Collections.Generic.List`1')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.Dictionary-2 'System.Collections.Generic.Dictionary`2')  
- key: MPI processor rank (destination)  
- value: a set of pairs, containing the global index and the respective cell data  
