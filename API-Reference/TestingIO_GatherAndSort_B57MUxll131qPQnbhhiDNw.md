#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation](BoSSS_Foundation.md 'BoSSS.Foundation').[TestingIO](TestingIO.md 'BoSSS.Foundation.TestingIO')
## TestingIO.GatherAndSort(IGridData, double[][]) Method
Gathers cell-wise data on rank 0 in a sorted fashion (independent of grid permutation), which can be   
compared among different runs, with different MPI sizes.  
```csharp
public static double[][] GatherAndSort(BoSSS.Foundation.Grid.IGridData G, double[][] Columns);
```
#### Parameters
<a name='BoSSS_Foundation_TestingIO_GatherAndSort(BoSSS_Foundation_Grid_IGridData_double____)_G'></a>
`G` [IGridData](IGridData.md 'BoSSS.Foundation.Grid.IGridData')  
  
<a name='BoSSS_Foundation_TestingIO_GatherAndSort(BoSSS_Foundation_Grid_IGridData_double____)_Columns'></a>
`Columns` [System.Double](https://docs.microsoft.com/en-us/dotnet/api/System.Double 'System.Double')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
  
#### Returns
[System.Double](https://docs.microsoft.com/en-us/dotnet/api/System.Double 'System.Double')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
