#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.IO](BoSSS_Foundation_IO.md 'BoSSS.Foundation.IO').[StandardFsDriver](StandardFsDriver.md 'BoSSS.Foundation.IO.StandardFsDriver')
## StandardFsDriver.GetNewLog(string, Guid) Method
returns a text writer for logging information  
```csharp
public System.IO.TextWriter GetNewLog(string logName, System.Guid sessionGuid);
```
#### Parameters
<a name='BoSSS_Foundation_IO_StandardFsDriver_GetNewLog(string_System_Guid)_logName'></a>
`logName` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
name for the logfile;  
this name identifies the log within the session;  
  
<a name='BoSSS_Foundation_IO_StandardFsDriver_GetNewLog(string_System_Guid)_sessionGuid'></a>
`sessionGuid` [System.Guid](https://docs.microsoft.com/en-us/dotnet/api/System.Guid 'System.Guid')  
the session in which the log should be created.  
  
#### Returns
[System.IO.TextWriter](https://docs.microsoft.com/en-us/dotnet/api/System.IO.TextWriter 'System.IO.TextWriter')  

Implements [GetNewLog(string, Guid)](IFileSystemDriver_GetNewLog_UKtQsRPU56N+YFHHopqDQw.md 'BoSSS.Foundation.IO.IFileSystemDriver.GetNewLog(string, System.Guid)')  
