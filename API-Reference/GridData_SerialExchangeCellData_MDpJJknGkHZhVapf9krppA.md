#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Grid.Classic](BoSSS_Foundation_Grid_Classic.md 'BoSSS.Foundation.Grid.Classic').[GridData](GridData.md 'BoSSS.Foundation.Grid.Classic.GridData')
## GridData.SerialExchangeCellData(Cell[][]) Method
Gets the cell data for all process boundary cells on the neighboring process of the current process.  
```csharp
private System.Collections.Generic.List<System.Tuple<long,BoSSS.Foundation.Grid.Classic.Cell[]>> SerialExchangeCellData(BoSSS.Foundation.Grid.Classic.Cell[][] Cells);
```
#### Parameters
<a name='BoSSS_Foundation_Grid_Classic_GridData_SerialExchangeCellData(BoSSS_Foundation_Grid_Classic_Cell____)_Cells'></a>
`Cells` [Cell](Cell.md 'BoSSS.Foundation.Grid.Classic.Cell')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
  
#### Returns
[System.Collections.Generic.List&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.List-1 'System.Collections.Generic.List`1')[System.Tuple&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Tuple-2 'System.Tuple`2')[System.Int64](https://docs.microsoft.com/en-us/dotnet/api/System.Int64 'System.Int64')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Tuple-2 'System.Tuple`2')[Cell](Cell.md 'BoSSS.Foundation.Grid.Classic.Cell')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Tuple-2 'System.Tuple`2')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.List-1 'System.Collections.Generic.List`1')  
### Remarks
Copies the entire cell data to the neighboring process in order to update neighboring information between cells at the process boundary.  
