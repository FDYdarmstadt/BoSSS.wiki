#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation](BoSSS_Foundation.md 'BoSSS.Foundation').[UnsetteledCoordinateMapping](UnsetteledCoordinateMapping.md 'BoSSS.Foundation.UnsetteledCoordinateMapping')
## UnsetteledCoordinateMapping.GlobalUniqueCoordinateIndex_FromGlobal(int, long, int) Method
computes a global unique coordinate index ("global" means over all MPI processors)  
from a global field coordinate index (i.e. the tuple of field index   
[find](UnsetteledCoordinateMapping_GlobalUniqueCoordinateIndex_FromGlobal_Lm8p4odrfXTn6mbnefdMfg.md#BoSSS_Foundation_UnsetteledCoordinateMapping_GlobalUniqueCoordinateIndex_FromGlobal(int_long_int)_find 'BoSSS.Foundation.UnsetteledCoordinateMapping.GlobalUniqueCoordinateIndex_FromGlobal(int, long, int).find'), global cell index [jGlobal](UnsetteledCoordinateMapping_GlobalUniqueCoordinateIndex_FromGlobal_Lm8p4odrfXTn6mbnefdMfg.md#BoSSS_Foundation_UnsetteledCoordinateMapping_GlobalUniqueCoordinateIndex_FromGlobal(int_long_int)_jGlobal 'BoSSS.Foundation.UnsetteledCoordinateMapping.GlobalUniqueCoordinateIndex_FromGlobal(int, long, int).jGlobal') and   
DG coordinate index [n](UnsetteledCoordinateMapping_GlobalUniqueCoordinateIndex_FromGlobal_Lm8p4odrfXTn6mbnefdMfg.md#BoSSS_Foundation_UnsetteledCoordinateMapping_GlobalUniqueCoordinateIndex_FromGlobal(int_long_int)_n 'BoSSS.Foundation.UnsetteledCoordinateMapping.GlobalUniqueCoordinateIndex_FromGlobal(int, long, int).n')).  
this index is unique over all fields (in this mapping), over all cells, over all basis functions;  
```csharp
public long GlobalUniqueCoordinateIndex_FromGlobal(int find, long jGlobal, int n);
```
#### Parameters
<a name='BoSSS_Foundation_UnsetteledCoordinateMapping_GlobalUniqueCoordinateIndex_FromGlobal(int_long_int)_find'></a>
`find` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
the field or basis index (see [BasisS](UnsetteledCoordinateMapping_BasisS.md 'BoSSS.Foundation.UnsetteledCoordinateMapping.BasisS'));  
  
<a name='BoSSS_Foundation_UnsetteledCoordinateMapping_GlobalUniqueCoordinateIndex_FromGlobal(int_long_int)_jGlobal'></a>
`jGlobal` [System.Int64](https://docs.microsoft.com/en-us/dotnet/api/System.Int64 'System.Int64')  
global cell index
  
<a name='BoSSS_Foundation_UnsetteledCoordinateMapping_GlobalUniqueCoordinateIndex_FromGlobal(int_long_int)_n'></a>
`n` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
basis index.
  
#### Returns
[System.Int64](https://docs.microsoft.com/en-us/dotnet/api/System.Int64 'System.Int64')  
the global DG coordinate index for the given parameters.  
### Remarks
The global unique coordinate index is unique over all fields (in this mapping),   
over all cells, over all basis functions, over all MPI processes in the current  
communicator.  
