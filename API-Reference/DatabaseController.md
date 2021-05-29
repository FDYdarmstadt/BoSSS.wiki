#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.IO](BoSSS_Foundation_IO.md 'BoSSS.Foundation.IO')
## DatabaseController Class
Manages operations on higher-level objects of a database,  
e.g. session and grid info objects, as opposed to the file-based  
operations in [IFileSystemDriver](IFileSystemDriver.md 'BoSSS.Foundation.IO.IFileSystemDriver')
```csharp
public class DatabaseController :
BoSSS.Foundation.IO.IDatabaseController
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; DatabaseController  

Implements [IDatabaseController](IDatabaseController.md 'BoSSS.Foundation.IO.IDatabaseController')  

| Constructors | |
| :--- | :--- |
| [DatabaseController(DatabaseInfo)](DatabaseController__ctor_uzDmE1OTcCjmAgsnxzYsdA.md 'BoSSS.Foundation.IO.DatabaseController.DatabaseController(BoSSS.Foundation.IO.DatabaseInfo)') | Creates a new instance of [DatabaseController](DatabaseController.md 'BoSSS.Foundation.IO.DatabaseController') |

| Fields | |
| :--- | :--- |
| [m_Sessions](DatabaseController_m_Sessions.md 'BoSSS.Foundation.IO.DatabaseController.m_Sessions') | Cache for the database's session.<br/> |
| [PasswordCallback](DatabaseController_PasswordCallback.md 'BoSSS.Foundation.IO.DatabaseController.PasswordCallback') | Allows registering a callback function that can ask for passwords<br/>if the connection to the database is password-proected<br/> |

| Properties | |
| :--- | :--- |
| [Database](DatabaseController_Database.md 'BoSSS.Foundation.IO.DatabaseController.Database') | The driver's database<br/> |
| [DBDriver](DatabaseController_DBDriver.md 'BoSSS.Foundation.IO.DatabaseController.DBDriver') | IO DatabaseDriver for lower-level operations<br/> |
| [GridCount](DatabaseController_GridCount.md 'BoSSS.Foundation.IO.DatabaseController.GridCount') | The number of grids within this database. Does not require the<br/>actual grids to be loaded.<br/> |
| [Grids](DatabaseController_Grids.md 'BoSSS.Foundation.IO.DatabaseController.Grids') | A list of all grids within this database<br/> |
| [SessionCount](DatabaseController_SessionCount.md 'BoSSS.Foundation.IO.DatabaseController.SessionCount') | The number of sessions within this database. Does not require the<br/>actual sessions to be loaded.<br/> |
| [Sessions](DatabaseController_Sessions.md 'BoSSS.Foundation.IO.DatabaseController.Sessions') | The sessions associated with this driver's database<br/> |

| Methods | |
| :--- | :--- |
| [AddGridInitializationContext(IGridData)](DatabaseController_AddGridInitializationContext_spfSq2aDXmcw4G2h68uAoA.md 'BoSSS.Foundation.IO.DatabaseController.AddGridInitializationContext(BoSSS.Foundation.Grid.IGridData)') | Adds an initialization context for a particular grid object, i.e.<br/>such the grid data object and grid-global objects (like a basis)<br/>don't have to be created over and over again.<br/> |
| [CleanDatabase()](DatabaseController_CleanDatabase().md 'BoSSS.Foundation.IO.DatabaseController.CleanDatabase()') | Disposes of all unused objects in the database.<br/> |
| [ClearDatabase()](DatabaseController_ClearDatabase().md 'BoSSS.Foundation.IO.DatabaseController.ClearDatabase()') | Clears the entire database, leaving only the basic folder<br/>structure behind.<br/> |
| [CopyGrid(IGridInfo, IDatabaseInfo)](DatabaseController_CopyGrid_z59kOwTD1YE3dYgXNbVxJQ.md 'BoSSS.Foundation.IO.DatabaseController.CopyGrid(BoSSS.Foundation.IO.IGridInfo, BoSSS.Foundation.IO.IDatabaseInfo)') | Copies the grid to a new database without overwriting,<br/>i.e. the copy operation is only performed <br/>if the grid does not yet exist in the target database<br/> |
| [CopyOrMoveSession(ISessionInfo, IDatabaseInfo, bool)](DatabaseController_CopyOrMoveSession_n7V_qrkZd3jq1xgaEkzyzw.md 'BoSSS.Foundation.IO.DatabaseController.CopyOrMoveSession(BoSSS.Foundation.IO.ISessionInfo, BoSSS.Foundation.IO.IDatabaseInfo, bool)') | Copies or moves a session to another database.<br/> |
| [CopySession(ISessionInfo, IDatabaseInfo)](DatabaseController_CopySession_LZb5STJjr8cd33IyYHSFhw.md 'BoSSS.Foundation.IO.DatabaseController.CopySession(BoSSS.Foundation.IO.ISessionInfo, BoSSS.Foundation.IO.IDatabaseInfo)') | Copies a session to another database.<br/> |
| [DeleteGrid(IGridInfo, bool)](DatabaseController_DeleteGrid_l7_R2VleaANiNaScywrDJw.md 'BoSSS.Foundation.IO.DatabaseController.DeleteGrid(BoSSS.Foundation.IO.IGridInfo, bool)') | Deletes a grid from the database,<br/> |
| [DeleteSession(ISessionInfo)](DatabaseController_DeleteSession_WLJFb1G+ZNDnRUswjcB23A.md 'BoSSS.Foundation.IO.DatabaseController.DeleteSession(BoSSS.Foundation.IO.ISessionInfo)') | Deletes a session from the database and its files from the filesystem.<br/> |
| [DeleteTimestep(ITimestepInfo, bool)](DatabaseController_DeleteTimestep_5vGGSErwUaD8_IJ9GdiK+w.md 'BoSSS.Foundation.IO.DatabaseController.DeleteTimestep(BoSSS.Foundation.IO.ITimestepInfo, bool)') | Deletes a time-step from the database and its files from the file<br/>system.<br/> |
| [DeleteTimestep(ITimestepInfo)](DatabaseController_DeleteTimestep_X3n43cW14eEYIE8J2wSvDQ.md 'BoSSS.Foundation.IO.DatabaseController.DeleteTimestep(BoSSS.Foundation.IO.ITimestepInfo)') | Deletes a time-step from the database and its files from the file<br/>system.<br/> |
| [GetFileSystemDriver(string)](DatabaseController_GetFileSystemDriver_PGQ07ox0myTB08iuRzkCRQ.md 'BoSSS.Foundation.IO.DatabaseController.GetFileSystemDriver(string)') | Creates the appropriate file system driver for accessing the given<br/>[path](DatabaseController_GetFileSystemDriver_PGQ07ox0myTB08iuRzkCRQ.md#BoSSS_Foundation_IO_DatabaseController_GetFileSystemDriver(string)_path 'BoSSS.Foundation.IO.DatabaseController.GetFileSystemDriver(string).path') |
| [GetGridFiles(IGridInfo)](DatabaseController_GetGridFiles_Jle5FNqE64x5tlI8kB3r9A.md 'BoSSS.Foundation.IO.DatabaseController.GetGridFiles(BoSSS.Foundation.IO.IGridInfo)') | Retrieves all files associated with a grid.<br/> |
| [GetGridFiles(Guid, IDatabaseInfo)](DatabaseController_GetGridFiles_tKx1n8uo9BbksuD_g03r0g.md 'BoSSS.Foundation.IO.DatabaseController.GetGridFiles(System.Guid, BoSSS.Foundation.IO.IDatabaseInfo)') | Retrieves all files associated with a grid.<br/> |
| [GetGridInfo(Guid)](DatabaseController_GetGridInfo_bj7Ix50bs_6i3rwKOavBkA.md 'BoSSS.Foundation.IO.DatabaseController.GetGridInfo(System.Guid)') | Retrieves a grid information object by reading the grid file(s)<br/>stored in the specified database<br/> |
| [GetGridInfos(ISessionInfo)](DatabaseController_GetGridInfos_pvOcbLxvHqwMKMD2uZD47Q.md 'BoSSS.Foundation.IO.DatabaseController.GetGridInfos(BoSSS.Foundation.IO.ISessionInfo)') | Retrieves a grid information object by reading the grid file(s)<br/>associated with the specified [session](DatabaseController_GetGridInfos_pvOcbLxvHqwMKMD2uZD47Q.md#BoSSS_Foundation_IO_DatabaseController_GetGridInfos(BoSSS_Foundation_IO_ISessionInfo)_session 'BoSSS.Foundation.IO.DatabaseController.GetGridInfos(BoSSS.Foundation.IO.ISessionInfo).session').<br/> |
| [GetInitializationContext(ITimestepInfo)](DatabaseController_GetInitializationContext_gmG24UR8PjKpDN9tKSxZ1A.md 'BoSSS.Foundation.IO.DatabaseController.GetInitializationContext(BoSSS.Foundation.IO.ITimestepInfo)') | Retrieves the initialization for a particular time-step.<br/> |
| [GetSessionInfo(Guid)](DatabaseController_GetSessionInfo_TcunSjfGsRgl_+AWITABhA.md 'BoSSS.Foundation.IO.DatabaseController.GetSessionInfo(System.Guid)') | Obtains the session information associated with the given<br/>[sessionID](DatabaseController_GetSessionInfo_TcunSjfGsRgl_+AWITABhA.md#BoSSS_Foundation_IO_DatabaseController_GetSessionInfo(System_Guid)_sessionID 'BoSSS.Foundation.IO.DatabaseController.GetSessionInfo(System.Guid).sessionID') through deserialization.<br/> |
| [GetSessionInfos(IGridInfo)](DatabaseController_GetSessionInfos_uJZ0c6G42nObm630nGSGew.md 'BoSSS.Foundation.IO.DatabaseController.GetSessionInfos(BoSSS.Foundation.IO.IGridInfo)') | Retrieves all sessions using a particular [grid](DatabaseController_GetSessionInfos_uJZ0c6G42nObm630nGSGew.md#BoSSS_Foundation_IO_DatabaseController_GetSessionInfos(BoSSS_Foundation_IO_IGridInfo)_grid 'BoSSS.Foundation.IO.DatabaseController.GetSessionInfos(BoSSS.Foundation.IO.IGridInfo).grid').<br/> |
| [GetTimestepFiles(ISessionInfo)](DatabaseController_GetTimestepFiles_Q_5IAUz5jR62q_Azb0QVkw.md 'BoSSS.Foundation.IO.DatabaseController.GetTimestepFiles(BoSSS.Foundation.IO.ISessionInfo)') | Returns a collection of paths to all files associated with a session's timesteps.<br/> |
| [GetTimestepInfos(ISessionInfo)](DatabaseController_GetTimestepInfos_XtA2cwFWzt8UZeVakrm9og.md 'BoSSS.Foundation.IO.DatabaseController.GetTimestepInfos(BoSSS.Foundation.IO.ISessionInfo)') | Retrieves information about all time-steps in a session.<br/> |
| [IsDBFolderStructureValid(IDatabaseInfo)](DatabaseController_IsDBFolderStructureValid_sCNEaiALxUXgzVUD+ggBdA.md 'BoSSS.Foundation.IO.DatabaseController.IsDBFolderStructureValid(BoSSS.Foundation.IO.IDatabaseInfo)') | Checks whether the basic folder structure of a database is existing<br/> |
| [LoadDatabaseInfosFromXML()](DatabaseController_LoadDatabaseInfosFromXML().md 'BoSSS.Foundation.IO.DatabaseController.LoadDatabaseInfosFromXML()') | Loads the list of databases from the user's DBE.xml.<br/> |
| [LoadSessionInfos()](DatabaseController_LoadSessionInfos().md 'BoSSS.Foundation.IO.DatabaseController.LoadSessionInfos()') | Retrieves all session info objects of this database through<br/>deserialization. Strictly intended for populating<br/>[m_Sessions](DatabaseController_m_Sessions.md 'BoSSS.Foundation.IO.DatabaseController.m_Sessions').<br/> |
| [MoveSession(ISessionInfo, IDatabaseInfo)](DatabaseController_MoveSession_BvVl3DfAFjhkhJ5YxzbTUA.md 'BoSSS.Foundation.IO.DatabaseController.MoveSession(BoSSS.Foundation.IO.ISessionInfo, BoSSS.Foundation.IO.IDatabaseInfo)') | Moves a session to another database.<br/> |
| [SaveGridInfo(IGridInfo)](DatabaseController_SaveGridInfo_ioWAT2Hwk7yP1LgF+q7s8g.md 'BoSSS.Foundation.IO.DatabaseController.SaveGridInfo(BoSSS.Foundation.IO.IGridInfo)') | Saves a grid info object to the persistent memory.<br/> |
| [SaveSessionInfo(ISessionInfo)](DatabaseController_SaveSessionInfo_P6LC3D1ie+CrhD5emQD9+A.md 'BoSSS.Foundation.IO.DatabaseController.SaveSessionInfo(BoSSS.Foundation.IO.ISessionInfo)') | Saves a session info object to a file on the disk.<br/> |
