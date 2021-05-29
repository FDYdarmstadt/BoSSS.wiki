#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.IO](BoSSS_Foundation_IO.md 'BoSSS.Foundation.IO').[IFileSystemDriver](IFileSystemDriver.md 'BoSSS.Foundation.IO.IFileSystemDriver')
## IFileSystemDriver.GetNewLogStream(string, Guid) Method
Returns a stream for logging information within this session;  
```csharp
System.IO.Stream GetNewLogStream(string logName, System.Guid sessionGuid);
```
#### Parameters
<a name='BoSSS_Foundation_IO_IFileSystemDriver_GetNewLogStream(string_System_Guid)_logName'></a>
`logName` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
name for the log file;  
this name identifies the log within the session;  
  
<a name='BoSSS_Foundation_IO_IFileSystemDriver_GetNewLogStream(string_System_Guid)_sessionGuid'></a>
`sessionGuid` [System.Guid](https://docs.microsoft.com/en-us/dotnet/api/System.Guid 'System.Guid')  
the session in which the log should be created.  
  
#### Returns
[System.IO.Stream](https://docs.microsoft.com/en-us/dotnet/api/System.IO.Stream 'System.IO.Stream')  
