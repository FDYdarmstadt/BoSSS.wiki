#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.IO](BoSSS_Foundation_IO.md 'BoSSS.Foundation.IO').[StandardFsDriver](StandardFsDriver.md 'BoSSS.Foundation.IO.StandardFsDriver')
## StandardFsDriver.GetTimestepLogStream(Guid) Method
Returns a text reader for reading the timestep log.  
```csharp
public System.IO.Stream GetTimestepLogStream(System.Guid sessionGuid);
```
#### Parameters
<a name='BoSSS_Foundation_IO_StandardFsDriver_GetTimestepLogStream(System_Guid)_sessionGuid'></a>
`sessionGuid` [System.Guid](https://docs.microsoft.com/en-us/dotnet/api/System.Guid 'System.Guid')  
The ID of the session.
  
#### Returns
[System.IO.Stream](https://docs.microsoft.com/en-us/dotnet/api/System.IO.Stream 'System.IO.Stream')  
A text reader for the session's timestep log.

Implements [GetTimestepLogStream(Guid)](IFileSystemDriver_GetTimestepLogStream_xaj4p1zxPBhjVQwopBXR1w.md 'BoSSS.Foundation.IO.IFileSystemDriver.GetTimestepLogStream(System.Guid)')  
