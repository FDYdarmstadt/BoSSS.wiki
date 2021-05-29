#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.IO](BoSSS_Foundation_IO.md 'BoSSS.Foundation.IO').[IFileSystemDriver](IFileSystemDriver.md 'BoSSS.Foundation.IO.IFileSystemDriver')
## IFileSystemDriver.GetSessionInfoStream(bool, Guid) Method
returns a stream to save/load "SessionInfo"-objects;  
```csharp
System.IO.Stream GetSessionInfoStream(bool create, System.Guid sessionGuid);
```
#### Parameters
<a name='BoSSS_Foundation_IO_IFileSystemDriver_GetSessionInfoStream(bool_System_Guid)_create'></a>
`create` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
- true for a write stream (also overwriting)  
- false for a read stream;  
  
<a name='BoSSS_Foundation_IO_IFileSystemDriver_GetSessionInfoStream(bool_System_Guid)_sessionGuid'></a>
`sessionGuid` [System.Guid](https://docs.microsoft.com/en-us/dotnet/api/System.Guid 'System.Guid')  
the guid of the session for which the stream should be acquired;  
  
#### Returns
[System.IO.Stream](https://docs.microsoft.com/en-us/dotnet/api/System.IO.Stream 'System.IO.Stream')  
