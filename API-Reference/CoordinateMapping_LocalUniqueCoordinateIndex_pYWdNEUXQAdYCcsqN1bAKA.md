#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation](BoSSS_Foundation.md 'BoSSS.Foundation').[CoordinateMapping](CoordinateMapping.md 'BoSSS.Foundation.CoordinateMapping')
## CoordinateMapping.LocalUniqueCoordinateIndex(DGField, int, int) Method
computes a local unique coordinate index ("local" means local on this processor);  
this index is unique over all fields (in this mapping), over all cells, over all basis functions,   
but it's only locally (on this processor) valid.  
A local index in the update range (smaller than [UnsetteledCoordinateMapping.LocalLength](https://docs.microsoft.com/en-us/dotnet/api/UnsetteledCoordinateMapping.LocalLength 'UnsetteledCoordinateMapping.LocalLength')) can be converted into   
a global index by adding [ilPSP.Partitioning.i0](https://docs.microsoft.com/en-us/dotnet/api/ilPSP.Partitioning.i0 'ilPSP.Partitioning.i0').  
```csharp
public int LocalUniqueCoordinateIndex(BoSSS.Foundation.DGField f, int j, int n);
```
#### Parameters
<a name='BoSSS_Foundation_CoordinateMapping_LocalUniqueCoordinateIndex(BoSSS_Foundation_DGField_int_int)_f'></a>
`f` [DGField](DGField.md 'BoSSS.Foundation.DGField')  
the field
  
<a name='BoSSS_Foundation_CoordinateMapping_LocalUniqueCoordinateIndex(BoSSS_Foundation_DGField_int_int)_j'></a>
`j` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
local cell index
  
<a name='BoSSS_Foundation_CoordinateMapping_LocalUniqueCoordinateIndex(BoSSS_Foundation_DGField_int_int)_n'></a>
`n` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
basis index.
  
#### Returns
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
the local coordinate index for the given parameters.  
### Remarks
This method is not supported and will throw an exception   
if [Fields](CoordinateMapping_Fields.md 'BoSSS.Foundation.CoordinateMapping.Fields')==null.  
