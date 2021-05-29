#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.IO](BoSSS_Foundation_IO.md 'BoSSS.Foundation.IO').[IDatabaseDriver](IDatabaseDriver.md 'BoSSS.Foundation.IO.IDatabaseDriver')
## IDatabaseDriver.SaveVector&lt;T&gt;(IList&lt;T&gt;) Method
saves a vector to the database, allocating a guid automatically  
```csharp
System.Guid SaveVector<T>(System.Collections.Generic.IList<T> vector);
```
#### Type parameters
<a name='BoSSS_Foundation_IO_IDatabaseDriver_SaveVector_T_(System_Collections_Generic_IList_T_)_T'></a>
`T`  
  
#### Parameters
<a name='BoSSS_Foundation_IO_IDatabaseDriver_SaveVector_T_(System_Collections_Generic_IList_T_)_vector'></a>
`vector` [System.Collections.Generic.IList&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IList-1 'System.Collections.Generic.IList`1')[T](IDatabaseDriver_SaveVector_+7hEc0be946_ADc6b+qqzg.md#BoSSS_Foundation_IO_IDatabaseDriver_SaveVector_T_(System_Collections_Generic_IList_T_)_T 'BoSSS.Foundation.IO.IDatabaseDriver.SaveVector&lt;T&gt;(System.Collections.Generic.IList&lt;T&gt;).T')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IList-1 'System.Collections.Generic.IList`1')  
  
#### Returns
[System.Guid](https://docs.microsoft.com/en-us/dotnet/api/System.Guid 'System.Guid')  
the guid that was allocated to identify the vector within the storage system  
