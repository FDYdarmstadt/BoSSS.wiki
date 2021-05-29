#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Grid.Classic](BoSSS_Foundation_Grid_Classic.md 'BoSSS.Foundation.Grid.Classic').[GridData](GridData.md 'BoSSS.Foundation.Grid.Classic.GridData').[Parallelization](GridData_Parallelization.md 'BoSSS.Foundation.Grid.Classic.GridData.Parallelization')
## GridData.Parallelization.GetGlobalCellIndex(int) Method
conversion of local cell indices to global ones  
```csharp
public long GetGlobalCellIndex(int jCellLocal);
```
#### Parameters
<a name='BoSSS_Foundation_Grid_Classic_GridData_Parallelization_GetGlobalCellIndex(int)_jCellLocal'></a>
`jCellLocal` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
A local cell index; the valid range includes external/ghost  
cells, i.e. the highest admissible number is  
[Count](GridData_CellData_Count.md 'BoSSS.Foundation.Grid.Classic.GridData.CellData.Count')-1.  
  
#### Returns
[System.Int64](https://docs.microsoft.com/en-us/dotnet/api/System.Int64 'System.Int64')  
