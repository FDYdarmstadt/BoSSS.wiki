#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.IO](BoSSS_Foundation_IO.md 'BoSSS.Foundation.IO').[IFileSystemDriver](IFileSystemDriver.md 'BoSSS.Foundation.IO.IFileSystemDriver')
## IFileSystemDriver.GetTimestepLogPath(Guid) Method
Returns the path to the time-step log.  
```csharp
string GetTimestepLogPath(System.Guid sessionGuid);
```
#### Parameters
<a name='BoSSS_Foundation_IO_IFileSystemDriver_GetTimestepLogPath(System_Guid)_sessionGuid'></a>
`sessionGuid` [System.Guid](https://docs.microsoft.com/en-us/dotnet/api/System.Guid 'System.Guid')  
The ID of the session.
  
#### Returns
[System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
The path to the session's time-step log.
