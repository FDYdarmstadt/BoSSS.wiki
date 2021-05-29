#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.IO](BoSSS_Foundation_IO.md 'BoSSS.Foundation.IO').[IFileSystemDriver](IFileSystemDriver.md 'BoSSS.Foundation.IO.IFileSystemDriver')
## IFileSystemDriver.GetDistVectorDataStream(bool, Guid, int) Method
```csharp
System.IO.Stream GetDistVectorDataStream(bool create, System.Guid vecGuid, int part);
```
#### Parameters
<a name='BoSSS_Foundation_IO_IFileSystemDriver_GetDistVectorDataStream(bool_System_Guid_int)_create'></a>
`create` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
true for a write stream, false for a read stream
  
<a name='BoSSS_Foundation_IO_IFileSystemDriver_GetDistVectorDataStream(bool_System_Guid_int)_vecGuid'></a>
`vecGuid` [System.Guid](https://docs.microsoft.com/en-us/dotnet/api/System.Guid 'System.Guid')  
The caller (some method of the IO-DatabaseDriver class [DatabaseDriver](DatabaseDriver.md 'BoSSS.Foundation.IO.DatabaseDriver'))  
ensures that this parameter is equal on all  
MPI processes;  
  
<a name='BoSSS_Foundation_IO_IFileSystemDriver_GetDistVectorDataStream(bool_System_Guid_int)_part'></a>
`part` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
#### Returns
[System.IO.Stream](https://docs.microsoft.com/en-us/dotnet/api/System.IO.Stream 'System.IO.Stream')  
