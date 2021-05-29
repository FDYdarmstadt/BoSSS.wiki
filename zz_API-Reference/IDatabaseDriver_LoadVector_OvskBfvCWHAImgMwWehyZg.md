#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.IO](BoSSS_Foundation_IO.md 'BoSSS.Foundation.IO').[IDatabaseDriver](IDatabaseDriver.md 'BoSSS.Foundation.IO.IDatabaseDriver')
## IDatabaseDriver.LoadVector&lt;T&gt;(Guid, Partitioning) Method
Loads a vector from the database  
```csharp
System.Collections.Generic.IList<T> LoadVector<T>(System.Guid id, ref ilPSP.Partitioning part);
```
#### Type parameters
<a name='BoSSS_Foundation_IO_IDatabaseDriver_LoadVector_T_(System_Guid_ilPSP_Partitioning)_T'></a>
`T`  
  
#### Parameters
<a name='BoSSS_Foundation_IO_IDatabaseDriver_LoadVector_T_(System_Guid_ilPSP_Partitioning)_id'></a>
`id` [System.Guid](https://docs.microsoft.com/en-us/dotnet/api/System.Guid 'System.Guid')  
  
<a name='BoSSS_Foundation_IO_IDatabaseDriver_LoadVector_T_(System_Guid_ilPSP_Partitioning)_part'></a>
`part` [ilPSP.Partitioning](https://docs.microsoft.com/en-us/dotnet/api/ilPSP.Partitioning 'ilPSP.Partitioning')  
Optional partition of the vector among MPI processors: if null, a partition is defined by the loader logic.  
  
#### Returns
[System.Collections.Generic.IList&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IList-1 'System.Collections.Generic.IList`1')[T](IDatabaseDriver_LoadVector_OvskBfvCWHAImgMwWehyZg.md#BoSSS_Foundation_IO_IDatabaseDriver_LoadVector_T_(System_Guid_ilPSP_Partitioning)_T 'BoSSS.Foundation.IO.IDatabaseDriver.LoadVector&lt;T&gt;(System.Guid, ilPSP.Partitioning).T')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IList-1 'System.Collections.Generic.IList`1')  
