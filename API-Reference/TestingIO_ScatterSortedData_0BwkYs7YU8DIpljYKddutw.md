#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation](BoSSS_Foundation.md 'BoSSS.Foundation').[TestingIO](TestingIO.md 'BoSSS.Foundation.TestingIO')
## TestingIO.ScatterSortedData(IGridData, double[][]) Method
Scatters data from rank 0 (independent of grid permutation) to all processes, according to MPI partition.  
```csharp
public static double[][] ScatterSortedData(BoSSS.Foundation.Grid.IGridData G, double[][] SortedDataColumns);
```
#### Parameters
<a name='BoSSS_Foundation_TestingIO_ScatterSortedData(BoSSS_Foundation_Grid_IGridData_double____)_G'></a>
`G` [IGridData](IGridData.md 'BoSSS.Foundation.Grid.IGridData')  
  
<a name='BoSSS_Foundation_TestingIO_ScatterSortedData(BoSSS_Foundation_Grid_IGridData_double____)_SortedDataColumns'></a>
`SortedDataColumns` [System.Double](https://docs.microsoft.com/en-us/dotnet/api/System.Double 'System.Double')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
Data, sorted according to GlobalId, at rank 0
  
#### Returns
[System.Double](https://docs.microsoft.com/en-us/dotnet/api/System.Double 'System.Double')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
