#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Grid.Classic](BoSSS_Foundation_Grid_Classic.md 'BoSSS.Foundation.Grid.Classic').[GridData](GridData.md 'BoSSS.Foundation.Grid.Classic.GridData').[Parallelization](GridData_Parallelization.md 'BoSSS.Foundation.Grid.Classic.GridData.Parallelization')
## GridData.Parallelization.GetLocalCellIndex(long) Method
Conversion of global cell indices to local cell indices  
```csharp
public int GetLocalCellIndex(long globalCellIndex);
```
#### Parameters
<a name='BoSSS_Foundation_Grid_Classic_GridData_Parallelization_GetLocalCellIndex(long)_globalCellIndex'></a>
`globalCellIndex` [System.Int64](https://docs.microsoft.com/en-us/dotnet/api/System.Int64 'System.Int64')  
  
#### Returns
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
### Remarks
The conversion can only be done for cells which are stored on  
this MPI process;  
