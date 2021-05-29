#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.IO](BoSSS_Foundation_IO.md 'BoSSS.Foundation.IO')
## NullDatabaseController Class
A null object for [IDatabaseController](IDatabaseController.md 'BoSSS.Foundation.IO.IDatabaseController')
```csharp
public class NullDatabaseController :
BoSSS.Foundation.IO.IDatabaseController
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; NullDatabaseController  

Implements [IDatabaseController](IDatabaseController.md 'BoSSS.Foundation.IO.IDatabaseController')  

| Constructors | |
| :--- | :--- |
| [NullDatabaseController()](NullDatabaseController_NullDatabaseController().md 'BoSSS.Foundation.IO.NullDatabaseController.NullDatabaseController()') | Hides the public default constructor<br/> |

| Fields | |
| :--- | :--- |
| [Instance](NullDatabaseController_Instance.md 'BoSSS.Foundation.IO.NullDatabaseController.Instance') | The one and only instance (reference equality)<br/> |

| Properties | |
| :--- | :--- |
| [Database](NullDatabaseController_Database.md 'BoSSS.Foundation.IO.NullDatabaseController.Database') | Not implemented.<br/> |
| [DBDriver](NullDatabaseController_DBDriver.md 'BoSSS.Foundation.IO.NullDatabaseController.DBDriver') | Returns a new driver using a [NullFileSystemDriver](NullFileSystemDriver.md 'BoSSS.Foundation.IO.NullFileSystemDriver') |
| [Grids](NullDatabaseController_Grids.md 'BoSSS.Foundation.IO.NullDatabaseController.Grids') | An empty list.<br/> |
| [Sessions](NullDatabaseController_Sessions.md 'BoSSS.Foundation.IO.NullDatabaseController.Sessions') | An empty list.<br/> |

| Methods | |
| :--- | :--- |
| [AddGridInitializationContext(IGridData)](NullDatabaseController_AddGridInitializationContext_s9QgL6BlLYRNihrz+mZEpg.md 'BoSSS.Foundation.IO.NullDatabaseController.AddGridInitializationContext(BoSSS.Foundation.Grid.IGridData)') | Does nothing.<br/> |
| [CleanDatabase()](NullDatabaseController_CleanDatabase().md 'BoSSS.Foundation.IO.NullDatabaseController.CleanDatabase()') | Does nothing.<br/> |
| [ClearDatabase()](NullDatabaseController_ClearDatabase().md 'BoSSS.Foundation.IO.NullDatabaseController.ClearDatabase()') | Does nothing.<br/> |
| [CopyGrid(IGridInfo, IDatabaseInfo)](NullDatabaseController_CopyGrid_dQU+kfkv_UJkEkj39Q6F4Q.md 'BoSSS.Foundation.IO.NullDatabaseController.CopyGrid(BoSSS.Foundation.IO.IGridInfo, BoSSS.Foundation.IO.IDatabaseInfo)') | Does nothing and returns null.<br/> |
| [CopySession(ISessionInfo, IDatabaseInfo)](NullDatabaseController_CopySession_E2KRXkXyXTVi0MQuIbgHlw.md 'BoSSS.Foundation.IO.NullDatabaseController.CopySession(BoSSS.Foundation.IO.ISessionInfo, BoSSS.Foundation.IO.IDatabaseInfo)') | Does nothing<br/> |
| [DeleteGrid(IGridInfo, bool)](NullDatabaseController_DeleteGrid_IsaNvXXt0Cx_jHh6iQz6NQ.md 'BoSSS.Foundation.IO.NullDatabaseController.DeleteGrid(BoSSS.Foundation.IO.IGridInfo, bool)') | Does nothing.<br/> |
| [DeleteGrid(IGridInfo)](NullDatabaseController_DeleteGrid_40th3+FK9CtUi7SxhHtcZw.md 'BoSSS.Foundation.IO.NullDatabaseController.DeleteGrid(BoSSS.Foundation.IO.IGridInfo)') | Does nothing.<br/> |
| [DeleteSession(ISessionInfo)](NullDatabaseController_DeleteSession__KKEQT_0RDh3zlsiw_Y8ig.md 'BoSSS.Foundation.IO.NullDatabaseController.DeleteSession(BoSSS.Foundation.IO.ISessionInfo)') | Does nothing<br/> |
| [DeleteTimestep(ITimestepInfo)](NullDatabaseController_DeleteTimestep_YJfB8ziT4ArGTthrV7Ntkw.md 'BoSSS.Foundation.IO.NullDatabaseController.DeleteTimestep(BoSSS.Foundation.IO.ITimestepInfo)') | Does nothing<br/> |
| [GetGridFiles(IGridInfo)](NullDatabaseController_GetGridFiles_wRunsCfXN2t67A_qXNJLEw.md 'BoSSS.Foundation.IO.NullDatabaseController.GetGridFiles(BoSSS.Foundation.IO.IGridInfo)') | Returns an empty list<br/> |
| [GetGridInfo(Guid)](NullDatabaseController_GetGridInfo_rdvcnlNQOKBGJnDbUnJjbw.md 'BoSSS.Foundation.IO.NullDatabaseController.GetGridInfo(System.Guid)') | Returns null<br/> |
| [GetGridInfos(ISessionInfo)](NullDatabaseController_GetGridInfos_TkkbGaOmazdKNGEPZcnFFA.md 'BoSSS.Foundation.IO.NullDatabaseController.GetGridInfos(BoSSS.Foundation.IO.ISessionInfo)') | Returns an empty list<br/> |
| [GetInitializationContext(ITimestepInfo)](NullDatabaseController_GetInitializationContext_IPfUPEx3J5pOgZIohXlI+A.md 'BoSSS.Foundation.IO.NullDatabaseController.GetInitializationContext(BoSSS.Foundation.IO.ITimestepInfo)') | Returns null.<br/> |
| [GetSessionInfo(Guid)](NullDatabaseController_GetSessionInfo_vWIfr3f5_0YpqD_motwPvQ.md 'BoSSS.Foundation.IO.NullDatabaseController.GetSessionInfo(System.Guid)') | Returns null<br/> |
| [GetSessionInfos(IGridInfo)](NullDatabaseController_GetSessionInfos_6qtBnkFTuREYs_Q_OlBkMA.md 'BoSSS.Foundation.IO.NullDatabaseController.GetSessionInfos(BoSSS.Foundation.IO.IGridInfo)') | Returns an empty list<br/> |
| [GetTimestepInfos(ISessionInfo)](NullDatabaseController_GetTimestepInfos_9F2kOkWa94nQvgLnmqO0YA.md 'BoSSS.Foundation.IO.NullDatabaseController.GetTimestepInfos(BoSSS.Foundation.IO.ISessionInfo)') | Returns an empty list<br/> |
| [MoveSession(ISessionInfo, IDatabaseInfo)](NullDatabaseController_MoveSession_znVgI9hCygrvT6eLTcbU0w.md 'BoSSS.Foundation.IO.NullDatabaseController.MoveSession(BoSSS.Foundation.IO.ISessionInfo, BoSSS.Foundation.IO.IDatabaseInfo)') | Does nothing<br/> |
| [SaveGridInfo(IGridInfo)](NullDatabaseController_SaveGridInfo_R+GcQhDarekbS41FUlCHmA.md 'BoSSS.Foundation.IO.NullDatabaseController.SaveGridInfo(BoSSS.Foundation.IO.IGridInfo)') | Does nothing.<br/> |
| [SaveSessionInfo(ISessionInfo)](NullDatabaseController_SaveSessionInfo_knY7L3WmcajYWEaA_dSc4w.md 'BoSSS.Foundation.IO.NullDatabaseController.SaveSessionInfo(BoSSS.Foundation.IO.ISessionInfo)') | Does nothing<br/> |
