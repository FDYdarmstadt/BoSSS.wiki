#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.IO](BoSSS_Foundation_IO.md 'BoSSS.Foundation.IO').[DatabaseDriver](DatabaseDriver.md 'BoSSS.Foundation.IO.DatabaseDriver')
## DatabaseDriver.SaveVector&lt;T&gt;(IList&lt;T&gt;, Guid) Method
saves a vector to the database, under a specified Guid  
```csharp
public void SaveVector<T>(System.Collections.Generic.IList<T> vector, System.Guid id);
```
#### Type parameters
<a name='BoSSS_Foundation_IO_DatabaseDriver_SaveVector_T_(System_Collections_Generic_IList_T__System_Guid)_T'></a>
`T`  
  
#### Parameters
<a name='BoSSS_Foundation_IO_DatabaseDriver_SaveVector_T_(System_Collections_Generic_IList_T__System_Guid)_vector'></a>
`vector` [System.Collections.Generic.IList&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IList-1 'System.Collections.Generic.IList`1')[T](DatabaseDriver_SaveVector_AwXVTP4pZo8pCVD9Vi8Wxg.md#BoSSS_Foundation_IO_DatabaseDriver_SaveVector_T_(System_Collections_Generic_IList_T__System_Guid)_T 'BoSSS.Foundation.IO.DatabaseDriver.SaveVector&lt;T&gt;(System.Collections.Generic.IList&lt;T&gt;, System.Guid).T')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IList-1 'System.Collections.Generic.IList`1')  
the part of the vector which is stored on the local process.  
  
<a name='BoSSS_Foundation_IO_DatabaseDriver_SaveVector_T_(System_Collections_Generic_IList_T__System_Guid)_id'></a>
`id` [System.Guid](https://docs.microsoft.com/en-us/dotnet/api/System.Guid 'System.Guid')  
the Guid under which the vector should be stored; must be the same  
on all MPI processes.  
  

Implements [SaveVector<T>(IList<T>, Guid)](IDatabaseDriver_SaveVector_bV_4aOjqfGO+hLWAls9xEg.md 'BoSSS.Foundation.IO.IDatabaseDriver.SaveVector&lt;T&gt;(System.Collections.Generic.IList&lt;T&gt;, System.Guid)')  
