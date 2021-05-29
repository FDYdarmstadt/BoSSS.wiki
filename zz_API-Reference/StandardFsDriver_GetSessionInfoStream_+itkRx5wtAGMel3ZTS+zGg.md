#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.IO](BoSSS_Foundation_IO.md 'BoSSS.Foundation.IO').[StandardFsDriver](StandardFsDriver.md 'BoSSS.Foundation.IO.StandardFsDriver')
## StandardFsDriver.GetSessionInfoStream(bool, Guid) Method
See [IFileSystemDriver](IFileSystemDriver.md 'BoSSS.Foundation.IO.IFileSystemDriver')
```csharp
public System.IO.Stream GetSessionInfoStream(bool create, System.Guid sessionGuid);
```
#### Parameters
<a name='BoSSS_Foundation_IO_StandardFsDriver_GetSessionInfoStream(bool_System_Guid)_create'></a>
`create` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
- true for a write stream (also overwriting)  
- false for a read stream;  
  
<a name='BoSSS_Foundation_IO_StandardFsDriver_GetSessionInfoStream(bool_System_Guid)_sessionGuid'></a>
`sessionGuid` [System.Guid](https://docs.microsoft.com/en-us/dotnet/api/System.Guid 'System.Guid')  
  
#### Returns
[System.IO.Stream](https://docs.microsoft.com/en-us/dotnet/api/System.IO.Stream 'System.IO.Stream')  

Implements [GetSessionInfoStream(bool, Guid)](IFileSystemDriver_GetSessionInfoStream_xEva2aboLsp8AoTejeFL2g.md 'BoSSS.Foundation.IO.IFileSystemDriver.GetSessionInfoStream(bool, System.Guid)')  
