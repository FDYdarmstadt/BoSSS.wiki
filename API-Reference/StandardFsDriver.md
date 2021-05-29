#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.IO](BoSSS_Foundation_IO.md 'BoSSS.Foundation.IO')
## StandardFsDriver Class
IO driver for standard file systems;  
```csharp
public class StandardFsDriver :
BoSSS.Foundation.IO.IFileSystemDriver,
System.IDisposable
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; StandardFsDriver  

Implements [IFileSystemDriver](IFileSystemDriver.md 'BoSSS.Foundation.IO.IFileSystemDriver'), [System.IDisposable](https://docs.microsoft.com/en-us/dotnet/api/System.IDisposable 'System.IDisposable')  

| Constructors | |
| :--- | :--- |
| [StandardFsDriver(string)](StandardFsDriver__ctor_gUHIAyy88hDLtbzU7TJQWw.md 'BoSSS.Foundation.IO.StandardFsDriver.StandardFsDriver(string)') | constructor<br/> |

| Fields | |
| :--- | :--- |
| [UnZippedDirectory](StandardFsDriver_UnZippedDirectory.md 'BoSSS.Foundation.IO.StandardFsDriver.UnZippedDirectory') | If database was extracted from zip file, this is the path, and on exit/dispose we have to delete it.<br/> |

| Properties | |
| :--- | :--- |
| [BasePath](StandardFsDriver_BasePath.md 'BoSSS.Foundation.IO.StandardFsDriver.BasePath') | Base path to a database<br/> |
| [DistVectorDataDir](StandardFsDriver_DistVectorDataDir.md 'BoSSS.Foundation.IO.StandardFsDriver.DistVectorDataDir') | relative path to data chunks of distributed vectors<br/> |
| [GridsDir](StandardFsDriver_GridsDir.md 'BoSSS.Foundation.IO.StandardFsDriver.GridsDir') | base directory for grids<br/> |
| [IsDisposed](StandardFsDriver_IsDisposed.md 'BoSSS.Foundation.IO.StandardFsDriver.IsDisposed') | true if [Dispose()](StandardFsDriver_Dispose().md 'BoSSS.Foundation.IO.StandardFsDriver.Dispose()') has been called<br/> |
| [SessionsDir](StandardFsDriver_SessionsDir.md 'BoSSS.Foundation.IO.StandardFsDriver.SessionsDir') | base directory of all sessions<br/> |
| [TimestepDir](StandardFsDriver_TimestepDir.md 'BoSSS.Foundation.IO.StandardFsDriver.TimestepDir') | relative path to timestep state objects<br/> |

| Methods | |
| :--- | :--- |
| [CreateSessionDirectory(Guid)](StandardFsDriver_CreateSessionDirectory_eCvHqvUsLlUP8sFnQqt8tA.md 'BoSSS.Foundation.IO.StandardFsDriver.CreateSessionDirectory(System.Guid)') | creates a new session directory.<br/> |
| [Dispose()](StandardFsDriver_Dispose().md 'BoSSS.Foundation.IO.StandardFsDriver.Dispose()') | closes logfiles, ...<br/> |
| [FileExists(string)](StandardFsDriver_FileExists_2uMEID_S3l_vXJsKTvLskg.md 'BoSSS.Foundation.IO.StandardFsDriver.FileExists(string)') | Tests whether a certain file exists in the database or not.<br/> |
| [GetAllDataVectorGUIDs()](StandardFsDriver_GetAllDataVectorGUIDs().md 'BoSSS.Foundation.IO.StandardFsDriver.GetAllDataVectorGUIDs()') | all guids in the 'data\headers' - subdirectoy<br/> |
| [GetAllGridGUIDs()](StandardFsDriver_GetAllGridGUIDs().md 'BoSSS.Foundation.IO.StandardFsDriver.GetAllGridGUIDs()') | all Guid's in the 'grids' - subdirectory<br/> |
| [GetAllSessionGUIDs()](StandardFsDriver_GetAllSessionGUIDs().md 'BoSSS.Foundation.IO.StandardFsDriver.GetAllSessionGUIDs()') | A list of the GUIDS of all sessions<br/> |
| [GetDistVectorDataStream(bool, Guid, int)](StandardFsDriver_GetDistVectorDataStream_Zc+Ov+zVgbqliFhf_FHIIg.md 'BoSSS.Foundation.IO.StandardFsDriver.GetDistVectorDataStream(bool, System.Guid, int)') |  |
| [GetGridStream(bool, Guid)](StandardFsDriver_GetGridStream_bWi28Xw430zW_WZqrw5lag.md 'BoSSS.Foundation.IO.StandardFsDriver.GetGridStream(bool, System.Guid)') | [GetGridStream(bool, Guid)](IFileSystemDriver_GetGridStream_bndyIgnPqR7RfxgNrgtrUA.md 'BoSSS.Foundation.IO.IFileSystemDriver.GetGridStream(bool, System.Guid)') |
| [GetNewLog(string, Guid)](StandardFsDriver_GetNewLog_6yEqwhviKNzigIzZ4fDoOA.md 'BoSSS.Foundation.IO.StandardFsDriver.GetNewLog(string, System.Guid)') | returns a text writer for logging information<br/> |
| [GetNewLogStream(string, Guid)](StandardFsDriver_GetNewLogStream_0_4IFQMVU__Z99N2B0Fjeg.md 'BoSSS.Foundation.IO.StandardFsDriver.GetNewLogStream(string, System.Guid)') | returns a stream for logging information<br/> |
| [GetSessionInfoStream(bool, Guid)](StandardFsDriver_GetSessionInfoStream_+itkRx5wtAGMel3ZTS+zGg.md 'BoSSS.Foundation.IO.StandardFsDriver.GetSessionInfoStream(bool, System.Guid)') | See [IFileSystemDriver](IFileSystemDriver.md 'BoSSS.Foundation.IO.IFileSystemDriver') |
| [GetTimestepLogPath(Guid)](StandardFsDriver_GetTimestepLogPath_O6OlOe+Emn+Rz3OHtsqjrg.md 'BoSSS.Foundation.IO.StandardFsDriver.GetTimestepLogPath(System.Guid)') | Returns the path to the time-step log.<br/> |
| [GetTimestepLogStream(Guid)](StandardFsDriver_GetTimestepLogStream_P5utV53HQiPghQcb0hQFvQ.md 'BoSSS.Foundation.IO.StandardFsDriver.GetTimestepLogStream(System.Guid)') | Returns a text reader for reading the timestep log.<br/> |
| [GetTimestepStream(bool, Guid)](StandardFsDriver_GetTimestepStream_xHeQJZjd1F_W7kDuM0KPDQ.md 'BoSSS.Foundation.IO.StandardFsDriver.GetTimestepStream(bool, System.Guid)') | See [IFileSystemDriver](IFileSystemDriver.md 'BoSSS.Foundation.IO.IFileSystemDriver') |
| [OpenFileCooperatively(bool, string, bool)](StandardFsDriver_OpenFileCooperatively_QGdAyb7pol6mwmZkiXkL7g.md 'BoSSS.Foundation.IO.StandardFsDriver.OpenFileCooperatively(bool, string, bool)') | This is intended for files which store log-files: <br/>Opens some file in the database **cooperatively**, i.e. if it is opened for writing ([create](StandardFsDriver_OpenFileCooperatively_QGdAyb7pol6mwmZkiXkL7g.md#BoSSS_Foundation_IO_StandardFsDriver_OpenFileCooperatively(bool_string_bool)_create 'BoSSS.Foundation.IO.StandardFsDriver.OpenFileCooperatively(bool, string, bool).create') == true)<br/>this method will allow reading by any other process.<br/>Simultaneous writing, however, should yield to an exception.<br/> |
| [OpenFileExclusiveBlocking(bool, string, bool)](StandardFsDriver_OpenFileExclusiveBlocking_jKb2zt1klED8Fq5dz4tCtQ.md 'BoSSS.Foundation.IO.StandardFsDriver.OpenFileExclusiveBlocking(bool, string, bool)') | This is intended for files which store objects: <br/>Opens some file in the database **exclusively**, i.e. if it is opened for writing ([create](StandardFsDriver_OpenFileExclusiveBlocking_jKb2zt1klED8Fq5dz4tCtQ.md#BoSSS_Foundation_IO_StandardFsDriver_OpenFileExclusiveBlocking(bool_string_bool)_create 'BoSSS.Foundation.IO.StandardFsDriver.OpenFileExclusiveBlocking(bool, string, bool).create') == true)<br/>this method will block on any other process <br/>for write **and read** operations until the file <br/>is released by the first process.<br/>Simultaneous reading should be allowed, however.<br/> |
| [ParseDirectory(string, string, bool)](StandardFsDriver_ParseDirectory_cg0DiO1blL6ZFFvVzLuOrA.md 'BoSSS.Foundation.IO.StandardFsDriver.ParseDirectory(string, string, bool)') | Gathers the [System.Guid](https://docs.microsoft.com/en-us/dotnet/api/System.Guid 'System.Guid')s from the names of the files and <br/>subdirectories in the specified [subdir](StandardFsDriver_ParseDirectory_cg0DiO1blL6ZFFvVzLuOrA.md#BoSSS_Foundation_IO_StandardFsDriver_ParseDirectory(string_string_bool)_subdir 'BoSSS.Foundation.IO.StandardFsDriver.ParseDirectory(string, string, bool).subdir').<br/> |
| [VerifyDirectoryStructure(string)](StandardFsDriver_VerifyDirectoryStructure_lZIrqnWb_Lo6SW7SDoQupw.md 'BoSSS.Foundation.IO.StandardFsDriver.VerifyDirectoryStructure(string)') | checks whether a path [path](StandardFsDriver_VerifyDirectoryStructure_lZIrqnWb_Lo6SW7SDoQupw.md#BoSSS_Foundation_IO_StandardFsDriver_VerifyDirectoryStructure(string)_path 'BoSSS.Foundation.IO.StandardFsDriver.VerifyDirectoryStructure(string).path') is the root<br/>of a valid BoSSS database (i.e. it contains all<br/>necessary subfolders);<br/>If it isn't, a [System.ArgumentException](https://docs.microsoft.com/en-us/dotnet/api/System.ArgumentException 'System.ArgumentException') is thrown;<br/> |
