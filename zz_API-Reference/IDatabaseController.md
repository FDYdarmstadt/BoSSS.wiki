#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.IO](BoSSS_Foundation_IO.md 'BoSSS.Foundation.IO')
## IDatabaseController Interface
Manages operations on higher-level objects of a database,  
e.g. session and grid info objects, as opposed to the file-based  
operations in [IFileSystemDriver](IFileSystemDriver.md 'BoSSS.Foundation.IO.IFileSystemDriver')
```csharp
public interface IDatabaseController
```

Derived  
&#8627; [DatabaseController](DatabaseController.md 'BoSSS.Foundation.IO.DatabaseController')  
&#8627; [NullDatabaseController](NullDatabaseController.md 'BoSSS.Foundation.IO.NullDatabaseController')  

| Properties | |
| :--- | :--- |
| [Database](IDatabaseController_Database.md 'BoSSS.Foundation.IO.IDatabaseController.Database') | The driver's database<br/> |
| [DBDriver](IDatabaseController_DBDriver.md 'BoSSS.Foundation.IO.IDatabaseController.DBDriver') | IO DatabaseDriver for lower-level operations<br/> |
| [Grids](IDatabaseController_Grids.md 'BoSSS.Foundation.IO.IDatabaseController.Grids') | The grids associated with this driver's database<br/> |
| [Sessions](IDatabaseController_Sessions.md 'BoSSS.Foundation.IO.IDatabaseController.Sessions') | The sessions associated with this driver's database<br/> |

| Methods | |
| :--- | :--- |
| [AddGridInitializationContext(IGridData)](IDatabaseController_AddGridInitializationContext_R1ac5u7sr6yz_0azf1fPmQ.md 'BoSSS.Foundation.IO.IDatabaseController.AddGridInitializationContext(BoSSS.Foundation.Grid.IGridData)') | Adds an initialization context for a particular grid object, i.e.<br/>such the grid data object and grid-global objects (like a basis)<br/>don't have to be created over and over again.<br/> |
| [CleanDatabase()](IDatabaseController_CleanDatabase().md 'BoSSS.Foundation.IO.IDatabaseController.CleanDatabase()') | Disposes of all unused objects in the database<br/> |
| [ClearDatabase()](IDatabaseController_ClearDatabase().md 'BoSSS.Foundation.IO.IDatabaseController.ClearDatabase()') | Clears the entire database, leaving only the basic folder<br/>structure behind<br/> |
| [CopyGrid(IGridInfo, IDatabaseInfo)](IDatabaseController_CopyGrid_mMXzEF4+7SKRGKdRN1OXmA.md 'BoSSS.Foundation.IO.IDatabaseController.CopyGrid(BoSSS.Foundation.IO.IGridInfo, BoSSS.Foundation.IO.IDatabaseInfo)') | Copies a grid to the given [destination](IDatabaseController_CopyGrid_mMXzEF4+7SKRGKdRN1OXmA.md#BoSSS_Foundation_IO_IDatabaseController_CopyGrid(BoSSS_Foundation_IO_IGridInfo_BoSSS_Foundation_IO_IDatabaseInfo)_destination 'BoSSS.Foundation.IO.IDatabaseController.CopyGrid(BoSSS.Foundation.IO.IGridInfo, BoSSS.Foundation.IO.IDatabaseInfo).destination') |
| [CopySession(ISessionInfo, IDatabaseInfo)](IDatabaseController_CopySession_NSEYfYt6zGVKO5C_IDUn9A.md 'BoSSS.Foundation.IO.IDatabaseController.CopySession(BoSSS.Foundation.IO.ISessionInfo, BoSSS.Foundation.IO.IDatabaseInfo)') | Copies a session to another database.<br/> |
| [DeleteGrid(IGridInfo, bool)](IDatabaseController_DeleteGrid_ZFj8Xievh7vptuOMwtJ1hA.md 'BoSSS.Foundation.IO.IDatabaseController.DeleteGrid(BoSSS.Foundation.IO.IGridInfo, bool)') | Deletes a grid from the database,<br/> |
| [DeleteSession(ISessionInfo)](IDatabaseController_DeleteSession_uab6yJZhv3GXYqBgCRbfpg.md 'BoSSS.Foundation.IO.IDatabaseController.DeleteSession(BoSSS.Foundation.IO.ISessionInfo)') | Deletes a session from a database.<br/> |
| [DeleteTimestep(ITimestepInfo)](IDatabaseController_DeleteTimestep_kvYZX45_J0SnurvFWlE8qw.md 'BoSSS.Foundation.IO.IDatabaseController.DeleteTimestep(BoSSS.Foundation.IO.ITimestepInfo)') | Deletes a time-step from the database and its files from the file<br/>system.<br/> |
| [GetGridFiles(IGridInfo)](IDatabaseController_GetGridFiles_1wMv5bFF0vtCq7DUyZJDiA.md 'BoSSS.Foundation.IO.IDatabaseController.GetGridFiles(BoSSS.Foundation.IO.IGridInfo)') | Retrieves all files associated with a grid.<br/> |
| [GetGridInfo(Guid)](IDatabaseController_GetGridInfo_HCbGZRj2F1kvewPDwDOgaw.md 'BoSSS.Foundation.IO.IDatabaseController.GetGridInfo(System.Guid)') | Retrieves the grid with the given [gridID](IDatabaseController_GetGridInfo_HCbGZRj2F1kvewPDwDOgaw.md#BoSSS_Foundation_IO_IDatabaseController_GetGridInfo(System_Guid)_gridID 'BoSSS.Foundation.IO.IDatabaseController.GetGridInfo(System.Guid).gridID').<br/> |
| [GetGridInfos(ISessionInfo)](IDatabaseController_GetGridInfos_KzW_QMphK1vm7uTUZyNH3w.md 'BoSSS.Foundation.IO.IDatabaseController.GetGridInfos(BoSSS.Foundation.IO.ISessionInfo)') | Retrieves information about all grids used by a given session.<br/> |
| [GetInitializationContext(ITimestepInfo)](IDatabaseController_GetInitializationContext_qVx4Fsivks7E1ozm9SwTaQ.md 'BoSSS.Foundation.IO.IDatabaseController.GetInitializationContext(BoSSS.Foundation.IO.ITimestepInfo)') | Retrieves the initialization for a particular time-step.<br/> |
| [GetSessionInfo(Guid)](IDatabaseController_GetSessionInfo_ajek3V3cNKYisZez_xNZbA.md 'BoSSS.Foundation.IO.IDatabaseController.GetSessionInfo(System.Guid)') | Obtains the session information associated with the given<br/>[sessionID](IDatabaseController_GetSessionInfo_ajek3V3cNKYisZez_xNZbA.md#BoSSS_Foundation_IO_IDatabaseController_GetSessionInfo(System_Guid)_sessionID 'BoSSS.Foundation.IO.IDatabaseController.GetSessionInfo(System.Guid).sessionID') through deserialization.<br/> |
| [GetSessionInfos(IGridInfo)](IDatabaseController_GetSessionInfos_WqGbrJ_8wgdryP0G45+kwQ.md 'BoSSS.Foundation.IO.IDatabaseController.GetSessionInfos(BoSSS.Foundation.IO.IGridInfo)') | Retrieves all sessions using a particular [grid](IDatabaseController_GetSessionInfos_WqGbrJ_8wgdryP0G45+kwQ.md#BoSSS_Foundation_IO_IDatabaseController_GetSessionInfos(BoSSS_Foundation_IO_IGridInfo)_grid 'BoSSS.Foundation.IO.IDatabaseController.GetSessionInfos(BoSSS.Foundation.IO.IGridInfo).grid').<br/> |
| [GetTimestepInfos(ISessionInfo)](IDatabaseController_GetTimestepInfos_1m_Bw12gyxsSFZbap8504w.md 'BoSSS.Foundation.IO.IDatabaseController.GetTimestepInfos(BoSSS.Foundation.IO.ISessionInfo)') | Gets all time step info objects for a given session.<br/> |
| [MoveSession(ISessionInfo, IDatabaseInfo)](IDatabaseController_MoveSession_LLOOwSrNQkid20VhuYZj6A.md 'BoSSS.Foundation.IO.IDatabaseController.MoveSession(BoSSS.Foundation.IO.ISessionInfo, BoSSS.Foundation.IO.IDatabaseInfo)') | Moves a session to another database.<br/> |
| [SaveGridInfo(IGridInfo)](IDatabaseController_SaveGridInfo_V_L5UjniYgApTVIaVIcHGQ.md 'BoSSS.Foundation.IO.IDatabaseController.SaveGridInfo(BoSSS.Foundation.IO.IGridInfo)') | Saves a grid info object to the persistent memory.<br/> |
| [SaveSessionInfo(ISessionInfo)](IDatabaseController_SaveSessionInfo_64C0Jj7ELsf8Uqo8xsfB6A.md 'BoSSS.Foundation.IO.IDatabaseController.SaveSessionInfo(BoSSS.Foundation.IO.ISessionInfo)') | Saves a session info object to the persistent memory.<br/> |
