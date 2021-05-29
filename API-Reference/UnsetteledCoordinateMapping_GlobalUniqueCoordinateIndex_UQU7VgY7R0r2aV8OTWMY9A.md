#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation](BoSSS_Foundation.md 'BoSSS.Foundation').[UnsetteledCoordinateMapping](UnsetteledCoordinateMapping.md 'BoSSS.Foundation.UnsetteledCoordinateMapping')
## UnsetteledCoordinateMapping.GlobalUniqueCoordinateIndex(int, int, int) Method
computes a global unique coordinate index ("global" means over all MPI processors)  
from a local field coordinate index (i.e. the tuple of field index   
[find](UnsetteledCoordinateMapping_GlobalUniqueCoordinateIndex_UQU7VgY7R0r2aV8OTWMY9A.md#BoSSS_Foundation_UnsetteledCoordinateMapping_GlobalUniqueCoordinateIndex(int_int_int)_find 'BoSSS.Foundation.UnsetteledCoordinateMapping.GlobalUniqueCoordinateIndex(int, int, int).find'), local cell index [j](UnsetteledCoordinateMapping_GlobalUniqueCoordinateIndex_UQU7VgY7R0r2aV8OTWMY9A.md#BoSSS_Foundation_UnsetteledCoordinateMapping_GlobalUniqueCoordinateIndex(int_int_int)_j 'BoSSS.Foundation.UnsetteledCoordinateMapping.GlobalUniqueCoordinateIndex(int, int, int).j') and   
DG coordinate index [n](UnsetteledCoordinateMapping_GlobalUniqueCoordinateIndex_UQU7VgY7R0r2aV8OTWMY9A.md#BoSSS_Foundation_UnsetteledCoordinateMapping_GlobalUniqueCoordinateIndex(int_int_int)_n 'BoSSS.Foundation.UnsetteledCoordinateMapping.GlobalUniqueCoordinateIndex(int, int, int).n')).  
```csharp
public long GlobalUniqueCoordinateIndex(int find, int j, int n);
```
#### Parameters
<a name='BoSSS_Foundation_UnsetteledCoordinateMapping_GlobalUniqueCoordinateIndex(int_int_int)_find'></a>
`find` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
the field or basis index (see [BasisS](UnsetteledCoordinateMapping_BasisS.md 'BoSSS.Foundation.UnsetteledCoordinateMapping.BasisS'));  
  
<a name='BoSSS_Foundation_UnsetteledCoordinateMapping_GlobalUniqueCoordinateIndex(int_int_int)_j'></a>
`j` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
local cell index
  
<a name='BoSSS_Foundation_UnsetteledCoordinateMapping_GlobalUniqueCoordinateIndex(int_int_int)_n'></a>
`n` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
basis index.
  
#### Returns
[System.Int64](https://docs.microsoft.com/en-us/dotnet/api/System.Int64 'System.Int64')  
the global DG coordinate index for the given parameters.  
### Remarks
The global unique coordinate index is unique over all fields (in this mapping),   
over all cells, over all basis functions, over all MPI processes in the current  
communicator.  
