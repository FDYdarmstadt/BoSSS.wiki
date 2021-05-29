#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.IO](BoSSS_Foundation_IO.md 'BoSSS.Foundation.IO')
## IFileSystemDriver Interface
This interface is used by the IO master ([DatabaseDriver](DatabaseDriver.md 'BoSSS.Foundation.IO.DatabaseDriver')) to access some   
storage device which supports streaming.  
```csharp
public interface IFileSystemDriver :
System.IDisposable
```

Derived  
&#8627; [NullFileSystemDriver](NullFileSystemDriver.md 'BoSSS.Foundation.IO.NullFileSystemDriver')  
&#8627; [StandardFsDriver](StandardFsDriver.md 'BoSSS.Foundation.IO.StandardFsDriver')  

Implements [System.IDisposable](https://docs.microsoft.com/en-us/dotnet/api/System.IDisposable 'System.IDisposable')  

| Properties | |
| :--- | :--- |
| [BasePath](IFileSystemDriver_BasePath.md 'BoSSS.Foundation.IO.IFileSystemDriver.BasePath') | Root path of this driver<br/> |
| [IsDisposed](IFileSystemDriver_IsDisposed.md 'BoSSS.Foundation.IO.IFileSystemDriver.IsDisposed') | Indicates whether this object has already been disposed<br/> |

| Methods | |
| :--- | :--- |
| [CreateSessionDirectory(Guid)](IFileSystemDriver_CreateSessionDirectory_Cb5hPasd9TGanVHANrIwtg.md 'BoSSS.Foundation.IO.IFileSystemDriver.CreateSessionDirectory(System.Guid)') | creates a new session directory.<br/> |
| [GetAllDataVectorGUIDs()](IFileSystemDriver_GetAllDataVectorGUIDs().md 'BoSSS.Foundation.IO.IFileSystemDriver.GetAllDataVectorGUIDs()') | a list of all Guid's of all data vectors;<br/> |
| [GetAllGridGUIDs()](IFileSystemDriver_GetAllGridGUIDs().md 'BoSSS.Foundation.IO.IFileSystemDriver.GetAllGridGUIDs()') | a list of all gird guids<br/> |
| [GetAllSessionGUIDs()](IFileSystemDriver_GetAllSessionGUIDs().md 'BoSSS.Foundation.IO.IFileSystemDriver.GetAllSessionGUIDs()') | A list of the GUIDS of all sessions<br/> |
| [GetDistVectorDataStream(bool, Guid, int)](IFileSystemDriver_GetDistVectorDataStream_h7CdtYO_WYhRRmYV4jK6CA.md 'BoSSS.Foundation.IO.IFileSystemDriver.GetDistVectorDataStream(bool, System.Guid, int)') |  |
| [GetGridStream(bool, Guid)](IFileSystemDriver_GetGridStream_bndyIgnPqR7RfxgNrgtrUA.md 'BoSSS.Foundation.IO.IFileSystemDriver.GetGridStream(bool, System.Guid)') | a stream to serialize grid objects (objects/classes derived from <br/>[BoSSS.Foundation.Grid.GridCommons](https://docs.microsoft.com/en-us/dotnet/api/BoSSS.Foundation.Grid.GridCommons 'BoSSS.Foundation.Grid.GridCommons'));<br/> |
| [GetNewLog(string, Guid)](IFileSystemDriver_GetNewLog_UKtQsRPU56N+YFHHopqDQw.md 'BoSSS.Foundation.IO.IFileSystemDriver.GetNewLog(string, System.Guid)') | returns a text writer for logging information within this session;<br/> |
| [GetNewLogStream(string, Guid)](IFileSystemDriver_GetNewLogStream_5iFTKqX_Nz7cC4nWjmbn0g.md 'BoSSS.Foundation.IO.IFileSystemDriver.GetNewLogStream(string, System.Guid)') | Returns a stream for logging information within this session;<br/> |
| [GetSessionInfoStream(bool, Guid)](IFileSystemDriver_GetSessionInfoStream_xEva2aboLsp8AoTejeFL2g.md 'BoSSS.Foundation.IO.IFileSystemDriver.GetSessionInfoStream(bool, System.Guid)') | returns a stream to save/load "SessionInfo"-objects;<br/> |
| [GetTimestepLogPath(Guid)](IFileSystemDriver_GetTimestepLogPath_TJP6iO3dAGI5MC3M7470aQ.md 'BoSSS.Foundation.IO.IFileSystemDriver.GetTimestepLogPath(System.Guid)') | Returns the path to the time-step log.<br/> |
| [GetTimestepLogStream(Guid)](IFileSystemDriver_GetTimestepLogStream_xaj4p1zxPBhjVQwopBXR1w.md 'BoSSS.Foundation.IO.IFileSystemDriver.GetTimestepLogStream(System.Guid)') | Returns a text reader for reading the time-step log.<br/> |
| [GetTimestepStream(bool, Guid)](IFileSystemDriver_GetTimestepStream_XET1QVoCYSxEDlVhiS1f+Q.md 'BoSSS.Foundation.IO.IFileSystemDriver.GetTimestepStream(bool, System.Guid)') | if no session guid was set (cf. [CreateSessionDirectory(Guid)](IFileSystemDriver_CreateSessionDirectory_Cb5hPasd9TGanVHANrIwtg.md 'BoSSS.Foundation.IO.IFileSystemDriver.CreateSessionDirectory(System.Guid)')), and<br/>[create](IFileSystemDriver_GetTimestepStream_XET1QVoCYSxEDlVhiS1f+Q.md#BoSSS_Foundation_IO_IFileSystemDriver_GetTimestepStream(bool_System_Guid)_create 'BoSSS.Foundation.IO.IFileSystemDriver.GetTimestepStream(bool, System.Guid).create') is true, a call to this method should<br/>either return null or throw an exception.<br/> |
