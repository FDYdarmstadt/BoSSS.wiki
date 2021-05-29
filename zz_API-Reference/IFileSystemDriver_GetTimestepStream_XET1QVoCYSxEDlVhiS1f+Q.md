#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.IO](BoSSS_Foundation_IO.md 'BoSSS.Foundation.IO').[IFileSystemDriver](IFileSystemDriver.md 'BoSSS.Foundation.IO.IFileSystemDriver')
## IFileSystemDriver.GetTimestepStream(bool, Guid) Method
if no session guid was set (cf. [CreateSessionDirectory(Guid)](IFileSystemDriver_CreateSessionDirectory_Cb5hPasd9TGanVHANrIwtg.md 'BoSSS.Foundation.IO.IFileSystemDriver.CreateSessionDirectory(System.Guid)')), and  
[create](IFileSystemDriver_GetTimestepStream_XET1QVoCYSxEDlVhiS1f+Q.md#BoSSS_Foundation_IO_IFileSystemDriver_GetTimestepStream(bool_System_Guid)_create 'BoSSS.Foundation.IO.IFileSystemDriver.GetTimestepStream(bool, System.Guid).create') is true, a call to this method should  
either return null or throw an exception.  
```csharp
System.IO.Stream GetTimestepStream(bool create, System.Guid id);
```
#### Parameters
<a name='BoSSS_Foundation_IO_IFileSystemDriver_GetTimestepStream(bool_System_Guid)_create'></a>
`create` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
true for a write stream, false for a read stream  
  
<a name='BoSSS_Foundation_IO_IFileSystemDriver_GetTimestepStream(bool_System_Guid)_id'></a>
`id` [System.Guid](https://docs.microsoft.com/en-us/dotnet/api/System.Guid 'System.Guid')  
The id of the time step;  
If [create](IFileSystemDriver_GetTimestepStream_XET1QVoCYSxEDlVhiS1f+Q.md#BoSSS_Foundation_IO_IFileSystemDriver_GetTimestepStream(bool_System_Guid)_create 'BoSSS.Foundation.IO.IFileSystemDriver.GetTimestepStream(bool, System.Guid).create') is true, the caller  
([DatabaseDriver](DatabaseDriver.md 'BoSSS.Foundation.IO.DatabaseDriver')) ensures that it  
is a newly created Guid. Otherwise, if [create](IFileSystemDriver_GetTimestepStream_XET1QVoCYSxEDlVhiS1f+Q.md#BoSSS_Foundation_IO_IFileSystemDriver_GetTimestepStream(bool_System_Guid)_create 'BoSSS.Foundation.IO.IFileSystemDriver.GetTimestepStream(bool, System.Guid).create') is  
false and no time-step with specified Guid exists in the database,  
some exception should be thrown. The caller (some method of the  
IO-DatabaseDriver class [DatabaseDriver](DatabaseDriver.md 'BoSSS.Foundation.IO.DatabaseDriver')) ensures that  
this parameter is equal on all MPI processes;  
  
#### Returns
[System.IO.Stream](https://docs.microsoft.com/en-us/dotnet/api/System.IO.Stream 'System.IO.Stream')  
