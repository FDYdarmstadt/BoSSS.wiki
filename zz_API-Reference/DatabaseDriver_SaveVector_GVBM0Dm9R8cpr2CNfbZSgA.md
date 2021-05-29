#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.IO](BoSSS_Foundation_IO.md 'BoSSS.Foundation.IO').[DatabaseDriver](DatabaseDriver.md 'BoSSS.Foundation.IO.DatabaseDriver')
## DatabaseDriver.SaveVector&lt;T&gt;(IList&lt;T&gt;) Method
Saves a vector to the database, allocating a GUID automatically.  
```csharp
public System.Guid SaveVector<T>(System.Collections.Generic.IList<T> vector);
```
#### Type parameters
<a name='BoSSS_Foundation_IO_DatabaseDriver_SaveVector_T_(System_Collections_Generic_IList_T_)_T'></a>
`T`  
  
#### Parameters
<a name='BoSSS_Foundation_IO_DatabaseDriver_SaveVector_T_(System_Collections_Generic_IList_T_)_vector'></a>
`vector` [System.Collections.Generic.IList&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IList-1 'System.Collections.Generic.IList`1')[T](DatabaseDriver_SaveVector_GVBM0Dm9R8cpr2CNfbZSgA.md#BoSSS_Foundation_IO_DatabaseDriver_SaveVector_T_(System_Collections_Generic_IList_T_)_T 'BoSSS.Foundation.IO.DatabaseDriver.SaveVector&lt;T&gt;(System.Collections.Generic.IList&lt;T&gt;).T')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IList-1 'System.Collections.Generic.IList`1')  
  
#### Returns
[System.Guid](https://docs.microsoft.com/en-us/dotnet/api/System.Guid 'System.Guid')  
The GUID that was allocated to identify the vector within the storage system.  

Implements [SaveVector<T>(IList<T>)](IDatabaseDriver_SaveVector_+7hEc0be946_ADc6b+qqzg.md 'BoSSS.Foundation.IO.IDatabaseDriver.SaveVector&lt;T&gt;(System.Collections.Generic.IList&lt;T&gt;)')  
