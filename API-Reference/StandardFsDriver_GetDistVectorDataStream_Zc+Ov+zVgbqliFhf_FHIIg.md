#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.IO](BoSSS_Foundation_IO.md 'BoSSS.Foundation.IO').[StandardFsDriver](StandardFsDriver.md 'BoSSS.Foundation.IO.StandardFsDriver')
## StandardFsDriver.GetDistVectorDataStream(bool, Guid, int) Method
```csharp
public System.IO.Stream GetDistVectorDataStream(bool create, System.Guid vecGuid, int part);
```
#### Parameters
<a name='BoSSS_Foundation_IO_StandardFsDriver_GetDistVectorDataStream(bool_System_Guid_int)_create'></a>
`create` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
true: creates a new file for writing, an exception is thrown if the file already exists;  
false: open a file for reading;  
  
<a name='BoSSS_Foundation_IO_StandardFsDriver_GetDistVectorDataStream(bool_System_Guid_int)_vecGuid'></a>
`vecGuid` [System.Guid](https://docs.microsoft.com/en-us/dotnet/api/System.Guid 'System.Guid')  
  
<a name='BoSSS_Foundation_IO_StandardFsDriver_GetDistVectorDataStream(bool_System_Guid_int)_part'></a>
`part` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
#### Returns
[System.IO.Stream](https://docs.microsoft.com/en-us/dotnet/api/System.IO.Stream 'System.IO.Stream')  

Implements [GetDistVectorDataStream(bool, Guid, int)](IFileSystemDriver_GetDistVectorDataStream_h7CdtYO_WYhRRmYV4jK6CA.md 'BoSSS.Foundation.IO.IFileSystemDriver.GetDistVectorDataStream(bool, System.Guid, int)')  
