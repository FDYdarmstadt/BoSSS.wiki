#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation](BoSSS_Foundation.md 'BoSSS.Foundation').[CoordinateMapping](CoordinateMapping.md 'BoSSS.Foundation.CoordinateMapping')
## CoordinateMapping.GlobalUniqueCoordinateIndex(DGField, int, int) Method
computes a global unique coordinate index ("global" means over all MPI processors);  
this index is unique over all fields (in this mapping), over all cells, over all basis functions;  
```csharp
public long GlobalUniqueCoordinateIndex(BoSSS.Foundation.DGField f, int j, int n);
```
#### Parameters
<a name='BoSSS_Foundation_CoordinateMapping_GlobalUniqueCoordinateIndex(BoSSS_Foundation_DGField_int_int)_f'></a>
`f` [DGField](DGField.md 'BoSSS.Foundation.DGField')  
the field
  
<a name='BoSSS_Foundation_CoordinateMapping_GlobalUniqueCoordinateIndex(BoSSS_Foundation_DGField_int_int)_j'></a>
`j` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
local cell index
  
<a name='BoSSS_Foundation_CoordinateMapping_GlobalUniqueCoordinateIndex(BoSSS_Foundation_DGField_int_int)_n'></a>
`n` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
basis index.
  
#### Returns
[System.Int64](https://docs.microsoft.com/en-us/dotnet/api/System.Int64 'System.Int64')  
the global DG coordinate index for the given parameters.  
