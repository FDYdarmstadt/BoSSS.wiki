#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.IO](BoSSS_Foundation_IO.md 'BoSSS.Foundation.IO').[StandardFsDriver](StandardFsDriver.md 'BoSSS.Foundation.IO.StandardFsDriver')
## StandardFsDriver.GetNewLogStream(string, Guid) Method
returns a stream for logging information  
```csharp
public System.IO.Stream GetNewLogStream(string logName, System.Guid sessionGuid);
```
#### Parameters
<a name='BoSSS_Foundation_IO_StandardFsDriver_GetNewLogStream(string_System_Guid)_logName'></a>
`logName` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
name for the logfile;  
this name identifies the log within the session;  
  
<a name='BoSSS_Foundation_IO_StandardFsDriver_GetNewLogStream(string_System_Guid)_sessionGuid'></a>
`sessionGuid` [System.Guid](https://docs.microsoft.com/en-us/dotnet/api/System.Guid 'System.Guid')  
the session in which the log should be created.  
  
#### Returns
[System.IO.Stream](https://docs.microsoft.com/en-us/dotnet/api/System.IO.Stream 'System.IO.Stream')  

Implements [GetNewLogStream(string, Guid)](IFileSystemDriver_GetNewLogStream_5iFTKqX_Nz7cC4nWjmbn0g.md 'BoSSS.Foundation.IO.IFileSystemDriver.GetNewLogStream(string, System.Guid)')  
