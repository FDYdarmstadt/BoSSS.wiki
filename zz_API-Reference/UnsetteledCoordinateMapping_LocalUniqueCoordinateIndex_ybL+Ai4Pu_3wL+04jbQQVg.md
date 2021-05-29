#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation](BoSSS_Foundation.md 'BoSSS.Foundation').[UnsetteledCoordinateMapping](UnsetteledCoordinateMapping.md 'BoSSS.Foundation.UnsetteledCoordinateMapping')
## UnsetteledCoordinateMapping.LocalUniqueCoordinateIndex(int, int, int) Method
computes a local unique coordinate index ("local" means local on this processor);  
this index is unique over all fields (in this mapping), over all cells, over all basis functions,   
but it's only locally (on this processor) valid.  
A local index in the update range (smaller than [NUpdate](https://docs.microsoft.com/en-us/dotnet/api/NUpdate 'NUpdate')) can be converted into   
a global index by adding [ilPSP.Partitioning.i0](https://docs.microsoft.com/en-us/dotnet/api/ilPSP.Partitioning.i0 'ilPSP.Partitioning.i0').  
```csharp
public int LocalUniqueCoordinateIndex(int find, int j, int n);
```
#### Parameters
<a name='BoSSS_Foundation_UnsetteledCoordinateMapping_LocalUniqueCoordinateIndex(int_int_int)_find'></a>
`find` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
the field or basis index (see [BasisS](UnsetteledCoordinateMapping_BasisS.md 'BoSSS.Foundation.UnsetteledCoordinateMapping.BasisS'));  
  
<a name='BoSSS_Foundation_UnsetteledCoordinateMapping_LocalUniqueCoordinateIndex(int_int_int)_j'></a>
`j` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
local cell index
  
<a name='BoSSS_Foundation_UnsetteledCoordinateMapping_LocalUniqueCoordinateIndex(int_int_int)_n'></a>
`n` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
basis index.
  
#### Returns
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
the local coordinate index for the given parameters.  
