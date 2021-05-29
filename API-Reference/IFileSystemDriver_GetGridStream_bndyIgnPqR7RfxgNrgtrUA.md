#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.IO](BoSSS_Foundation_IO.md 'BoSSS.Foundation.IO').[IFileSystemDriver](IFileSystemDriver.md 'BoSSS.Foundation.IO.IFileSystemDriver')
## IFileSystemDriver.GetGridStream(bool, Guid) Method
a stream to serialize grid objects (objects/classes derived from   
[BoSSS.Foundation.Grid.GridCommons](https://docs.microsoft.com/en-us/dotnet/api/BoSSS.Foundation.Grid.GridCommons 'BoSSS.Foundation.Grid.GridCommons'));  
```csharp
System.IO.Stream GetGridStream(bool create, System.Guid gridGuid);
```
#### Parameters
<a name='BoSSS_Foundation_IO_IFileSystemDriver_GetGridStream(bool_System_Guid)_create'></a>
`create` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
true for a write stream, false for a read stream  
  
<a name='BoSSS_Foundation_IO_IFileSystemDriver_GetGridStream(bool_System_Guid)_gridGuid'></a>
`gridGuid` [System.Guid](https://docs.microsoft.com/en-us/dotnet/api/System.Guid 'System.Guid')  
The id of the grid (see  
[BoSSS.Foundation.Grid.GridCommons.GridGuid](https://docs.microsoft.com/en-us/dotnet/api/BoSSS.Foundation.Grid.GridCommons.GridGuid 'BoSSS.Foundation.Grid.GridCommons.GridGuid')); If  
[create](IFileSystemDriver_GetGridStream_bndyIgnPqR7RfxgNrgtrUA.md#BoSSS_Foundation_IO_IFileSystemDriver_GetGridStream(bool_System_Guid)_create 'BoSSS.Foundation.IO.IFileSystemDriver.GetGridStream(bool, System.Guid).create') is true, the caller ensures that it is a  
newly created Guid. Otherwise, if [create](IFileSystemDriver_GetGridStream_bndyIgnPqR7RfxgNrgtrUA.md#BoSSS_Foundation_IO_IFileSystemDriver_GetGridStream(bool_System_Guid)_create 'BoSSS.Foundation.IO.IFileSystemDriver.GetGridStream(bool, System.Guid).create') is  
false and no field-state with specified Guid exists in the  
database, some exception should be thrown. The caller (some method  
of the IO-DatabaseDriver class [DatabaseDriver](DatabaseDriver.md 'BoSSS.Foundation.IO.DatabaseDriver'))  
ensures that this parameter is equal on all MPI processes;  
  
#### Returns
[System.IO.Stream](https://docs.microsoft.com/en-us/dotnet/api/System.IO.Stream 'System.IO.Stream')  
