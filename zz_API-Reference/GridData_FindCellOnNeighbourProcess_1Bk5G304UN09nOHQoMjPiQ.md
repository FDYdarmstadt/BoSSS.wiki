#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Grid.Classic](BoSSS_Foundation_Grid_Classic.md 'BoSSS.Foundation.Grid.Classic').[GridData](GridData.md 'BoSSS.Foundation.Grid.Classic.GridData')
## GridData.FindCellOnNeighbourProcess(List&lt;Tuple&lt;long,Cell[]&gt;&gt;, int, int, int) Method
Searches for a cell on the neighbour process and creates a temporary cell to create the neighbourship info.  
```csharp
private BoSSS.Foundation.Grid.Classic.Cell[] FindCellOnNeighbourProcess(System.Collections.Generic.List<System.Tuple<long,BoSSS.Foundation.Grid.Classic.Cell[]>> cellsOnNeighbourProcess, int localCellIndex, int leavesLength, out int neighbourProcess);
```
#### Parameters
<a name='BoSSS_Foundation_Grid_Classic_GridData_FindCellOnNeighbourProcess(System_Collections_Generic_List_System_Tuple_long_BoSSS_Foundation_Grid_Classic_Cell_____int_int_int)_cellsOnNeighbourProcess'></a>
`cellsOnNeighbourProcess` [System.Collections.Generic.List&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.List-1 'System.Collections.Generic.List`1')[System.Tuple&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Tuple-2 'System.Tuple`2')[System.Int64](https://docs.microsoft.com/en-us/dotnet/api/System.Int64 'System.Int64')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Tuple-2 'System.Tuple`2')[Cell](Cell.md 'BoSSS.Foundation.Grid.Classic.Cell')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Tuple-2 'System.Tuple`2')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.List-1 'System.Collections.Generic.List`1')  
  
<a name='BoSSS_Foundation_Grid_Classic_GridData_FindCellOnNeighbourProcess(System_Collections_Generic_List_System_Tuple_long_BoSSS_Foundation_Grid_Classic_Cell_____int_int_int)_localCellIndex'></a>
`localCellIndex` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
<a name='BoSSS_Foundation_Grid_Classic_GridData_FindCellOnNeighbourProcess(System_Collections_Generic_List_System_Tuple_long_BoSSS_Foundation_Grid_Classic_Cell_____int_int_int)_leavesLength'></a>
`leavesLength` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
No of cell subdivisions  
  
<a name='BoSSS_Foundation_Grid_Classic_GridData_FindCellOnNeighbourProcess(System_Collections_Generic_List_System_Tuple_long_BoSSS_Foundation_Grid_Classic_Cell_____int_int_int)_neighbourProcess'></a>
`neighbourProcess` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
MPI rank of respective cell cells  
  
#### Returns
[Cell](Cell.md 'BoSSS.Foundation.Grid.Classic.Cell')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
