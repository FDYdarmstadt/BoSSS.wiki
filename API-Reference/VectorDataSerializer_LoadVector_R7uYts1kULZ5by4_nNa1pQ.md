#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.IO](BoSSS_Foundation_IO.md 'BoSSS.Foundation.IO').[VectorDataSerializer](VectorDataSerializer.md 'BoSSS.Foundation.IO.VectorDataSerializer')
## VectorDataSerializer.LoadVector&lt;T&gt;(Guid, Partitioning) Method
Loads a vector from the database  
```csharp
public System.Collections.Generic.IList<T> LoadVector<T>(System.Guid id, ref ilPSP.Partitioning part);
```
#### Type parameters
<a name='BoSSS_Foundation_IO_VectorDataSerializer_LoadVector_T_(System_Guid_ilPSP_Partitioning)_T'></a>
`T`  
  
#### Parameters
<a name='BoSSS_Foundation_IO_VectorDataSerializer_LoadVector_T_(System_Guid_ilPSP_Partitioning)_id'></a>
`id` [System.Guid](https://docs.microsoft.com/en-us/dotnet/api/System.Guid 'System.Guid')  
  
<a name='BoSSS_Foundation_IO_VectorDataSerializer_LoadVector_T_(System_Guid_ilPSP_Partitioning)_part'></a>
`part` [ilPSP.Partitioning](https://docs.microsoft.com/en-us/dotnet/api/ilPSP.Partitioning 'ilPSP.Partitioning')  
Optional partition of the vector among MPI processors: if null, a  
partition is defined by the loader logic.  
  
#### Returns
[System.Collections.Generic.IList&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IList-1 'System.Collections.Generic.IList`1')[T](VectorDataSerializer_LoadVector_R7uYts1kULZ5by4_nNa1pQ.md#BoSSS_Foundation_IO_VectorDataSerializer_LoadVector_T_(System_Guid_ilPSP_Partitioning)_T 'BoSSS.Foundation.IO.VectorDataSerializer.LoadVector&lt;T&gt;(System.Guid, ilPSP.Partitioning).T')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IList-1 'System.Collections.Generic.IList`1')  
