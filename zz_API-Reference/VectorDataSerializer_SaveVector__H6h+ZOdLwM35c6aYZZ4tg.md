#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.IO](BoSSS_Foundation_IO.md 'BoSSS.Foundation.IO').[VectorDataSerializer](VectorDataSerializer.md 'BoSSS.Foundation.IO.VectorDataSerializer')
## VectorDataSerializer.SaveVector&lt;T&gt;(IList&lt;T&gt;) Method
Saves a vector to the database, allocating a GUID automatically.  
```csharp
public System.Guid SaveVector<T>(System.Collections.Generic.IList<T> vector);
```
#### Type parameters
<a name='BoSSS_Foundation_IO_VectorDataSerializer_SaveVector_T_(System_Collections_Generic_IList_T_)_T'></a>
`T`  
  
#### Parameters
<a name='BoSSS_Foundation_IO_VectorDataSerializer_SaveVector_T_(System_Collections_Generic_IList_T_)_vector'></a>
`vector` [System.Collections.Generic.IList&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IList-1 'System.Collections.Generic.IList`1')[T](VectorDataSerializer_SaveVector__H6h+ZOdLwM35c6aYZZ4tg.md#BoSSS_Foundation_IO_VectorDataSerializer_SaveVector_T_(System_Collections_Generic_IList_T_)_T 'BoSSS.Foundation.IO.VectorDataSerializer.SaveVector&lt;T&gt;(System.Collections.Generic.IList&lt;T&gt;).T')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IList-1 'System.Collections.Generic.IList`1')  
  
#### Returns
[System.Guid](https://docs.microsoft.com/en-us/dotnet/api/System.Guid 'System.Guid')  
The GUID that was allocated to identify the vector within the storage system.  
