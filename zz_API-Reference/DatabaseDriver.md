#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.IO](BoSSS_Foundation_IO.md 'BoSSS.Foundation.IO')
## DatabaseDriver Class
The (formerly called) IO-master provides storage access on an  
object-level (in comparison, [IFileSystemDriver](IFileSystemDriver.md 'BoSSS.Foundation.IO.IFileSystemDriver')-  
implementations provide IO on a stream-level), mainly by using  
serialization.  
```csharp
public class DatabaseDriver : BoSSS.Foundation.IO.MPIProcess,
BoSSS.Foundation.IO.IDatabaseDriver,
System.IDisposable
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; [MPIProcess](MPIProcess.md 'BoSSS.Foundation.IO.MPIProcess') &#129106; DatabaseDriver  

Implements [IDatabaseDriver](IDatabaseDriver.md 'BoSSS.Foundation.IO.IDatabaseDriver'), [System.IDisposable](https://docs.microsoft.com/en-us/dotnet/api/System.IDisposable 'System.IDisposable')  

| Constructors | |
| :--- | :--- |
| [DatabaseDriver(IFileSystemDriver)](DatabaseDriver__ctor_RgNgp8kGeUVNGwleiL9lRQ.md 'BoSSS.Foundation.IO.DatabaseDriver.DatabaseDriver(BoSSS.Foundation.IO.IFileSystemDriver)') |  |

| Fields | |
| :--- | :--- |
| [configAllreadyDone](DatabaseDriver_configAllreadyDone.md 'BoSSS.Foundation.IO.DatabaseDriver.configAllreadyDone') | some fucking fake.<br/> |
| [logger_output](DatabaseDriver_logger_output.md 'BoSSS.Foundation.IO.DatabaseDriver.logger_output') | need to close on dispose<br/> |

| Properties | |
| :--- | :--- |
| [FsDriver](DatabaseDriver_FsDriver.md 'BoSSS.Foundation.IO.DatabaseDriver.FsDriver') | the file system driver<br/> |

| Methods | |
| :--- | :--- |
| [CloseTraceFile()](DatabaseDriver_CloseTraceFile().md 'BoSSS.Foundation.IO.DatabaseDriver.CloseTraceFile()') | Tracing setup.<br/> |
| [CreateNewSession(IDatabaseInfo)](DatabaseDriver_CreateNewSession_G+UBiFm8u3QLDlLVLrzSsg.md 'BoSSS.Foundation.IO.DatabaseDriver.CreateNewSession(BoSSS.Foundation.IO.IDatabaseInfo)') | Creates a new session;<br/> |
| [GetNewLogStream(SessionInfo, string)](DatabaseDriver_GetNewLogStream_zNAsg5iVzOnxzeovLaV_vw.md 'BoSSS.Foundation.IO.DatabaseDriver.GetNewLogStream(BoSSS.Foundation.IO.SessionInfo, string)') | Returns a write-stream for some new log file.<br/> |
| [GetSessionDirectory(ISessionInfo)](DatabaseDriver_GetSessionDirectory_+WDvvag2KEZZcynUnBnpXw.md 'BoSSS.Foundation.IO.DatabaseDriver.GetSessionDirectory(BoSSS.Foundation.IO.ISessionInfo)') | Retrieves the directory where the files for the selected<br/>[session](DatabaseDriver_GetSessionDirectory_+WDvvag2KEZZcynUnBnpXw.md#BoSSS_Foundation_IO_DatabaseDriver_GetSessionDirectory(BoSSS_Foundation_IO_ISessionInfo)_session 'BoSSS.Foundation.IO.DatabaseDriver.GetSessionDirectory(BoSSS.Foundation.IO.ISessionInfo).session') are stored.<br/> |
| [GetTimestepGuids(Guid)](DatabaseDriver_GetTimestepGuids_zxuJavwRLxZhjGeJUJNBuw.md 'BoSSS.Foundation.IO.DatabaseDriver.GetTimestepGuids(System.Guid)') | Gathers all time-step IDs of a session.<br/> |
| [GridExists(Guid)](DatabaseDriver_GridExists_mS_P004+nDjV91_Ju0d2HA.md 'BoSSS.Foundation.IO.DatabaseDriver.GridExists(System.Guid)') | tests whether a grid with GUID [g](DatabaseDriver_GridExists_mS_P004+nDjV91_Ju0d2HA.md#BoSSS_Foundation_IO_DatabaseDriver_GridExists(System_Guid)_g 'BoSSS.Foundation.IO.DatabaseDriver.GridExists(System.Guid).g') exists in database, or not;<br/> |
| [InitTraceFile(SessionInfo)](DatabaseDriver_InitTraceFile_tpPNoVh1N5ceaZNvWJ4SWg.md 'BoSSS.Foundation.IO.DatabaseDriver.InitTraceFile(BoSSS.Foundation.IO.SessionInfo)') | Tracing setup.<br/> |
| [LoadFieldData(ITimestepInfo, IGridData, IEnumerable&lt;DGField&gt;)](DatabaseDriver_LoadFieldData_Tg6YTci2c2nzijy+SqUAQQ.md 'BoSSS.Foundation.IO.DatabaseDriver.LoadFieldData(BoSSS.Foundation.IO.ITimestepInfo, BoSSS.Foundation.Grid.IGridData, System.Collections.Generic.IEnumerable&lt;BoSSS.Foundation.DGField&gt;)') | Loads a time-step from the database into previously allocated<br/>DG-fields ([PreAllocatedFields](DatabaseDriver_LoadFieldData_Tg6YTci2c2nzijy+SqUAQQ.md#BoSSS_Foundation_IO_DatabaseDriver_LoadFieldData(BoSSS_Foundation_IO_ITimestepInfo_BoSSS_Foundation_Grid_IGridData_System_Collections_Generic_IEnumerable_BoSSS_Foundation_DGField_)_PreAllocatedFields 'BoSSS.Foundation.IO.DatabaseDriver.LoadFieldData(BoSSS.Foundation.IO.ITimestepInfo, BoSSS.Foundation.Grid.IGridData, System.Collections.Generic.IEnumerable&lt;BoSSS.Foundation.DGField&gt;).PreAllocatedFields')).<br/> |
| [LoadFields(ITimestepInfo, IGridData, IEnumerable&lt;string&gt;)](DatabaseDriver_LoadFields_ziYldMJLmLeXI6ujzcyJ3A.md 'BoSSS.Foundation.IO.DatabaseDriver.LoadFields(BoSSS.Foundation.IO.ITimestepInfo, BoSSS.Foundation.Grid.IGridData, System.Collections.Generic.IEnumerable&lt;string&gt;)') | Loads a time-step from the database.<br/> |
| [LoadGrid(Guid, IDatabaseInfo)](DatabaseDriver_LoadGrid_pdlYm+83tbEED5dLkqehQA.md 'BoSSS.Foundation.IO.DatabaseDriver.LoadGrid(System.Guid, BoSSS.Foundation.IO.IDatabaseInfo)') | loads the grid identified by uid from the<br/>given [database](DatabaseDriver_LoadGrid_pdlYm+83tbEED5dLkqehQA.md#BoSSS_Foundation_IO_DatabaseDriver_LoadGrid(System_Guid_BoSSS_Foundation_IO_IDatabaseInfo)_database 'BoSSS.Foundation.IO.DatabaseDriver.LoadGrid(System.Guid, BoSSS.Foundation.IO.IDatabaseInfo).database') |
| [LoadGridData(IGrid)](DatabaseDriver_LoadGridData_xgb4uMAagAW00isPdPLYOA.md 'BoSSS.Foundation.IO.DatabaseDriver.LoadGridData(BoSSS.Foundation.Grid.IGrid)') | Loads the actual grid data for the given [grid](DatabaseDriver_LoadGridData_xgb4uMAagAW00isPdPLYOA.md#BoSSS_Foundation_IO_DatabaseDriver_LoadGridData(BoSSS_Foundation_Grid_IGrid)_grid 'BoSSS.Foundation.IO.DatabaseDriver.LoadGridData(BoSSS.Foundation.Grid.IGrid).grid').<br/>That is, loads the actual cell data.<br/> |
| [LoadGridInfo(Guid, IDatabaseInfo)](DatabaseDriver_LoadGridInfo_sjIiOSOpoLP+d3Dz42yuPA.md 'BoSSS.Foundation.IO.DatabaseDriver.LoadGridInfo(System.Guid, BoSSS.Foundation.IO.IDatabaseInfo)') | Loads the grid info object for the given<br/>[gridId](DatabaseDriver_LoadGridInfo_sjIiOSOpoLP+d3Dz42yuPA.md#BoSSS_Foundation_IO_DatabaseDriver_LoadGridInfo(System_Guid_BoSSS_Foundation_IO_IDatabaseInfo)_gridId 'BoSSS.Foundation.IO.DatabaseDriver.LoadGridInfo(System.Guid, BoSSS.Foundation.IO.IDatabaseInfo).gridId') from the given<br/> |
| [LoadSession(Guid, IDatabaseInfo)](DatabaseDriver_LoadSession__eeE0OKvX+U8K0DaS61JIw.md 'BoSSS.Foundation.IO.DatabaseDriver.LoadSession(System.Guid, BoSSS.Foundation.IO.IDatabaseInfo)') | Loads the given [sessionId](DatabaseDriver_LoadSession__eeE0OKvX+U8K0DaS61JIw.md#BoSSS_Foundation_IO_DatabaseDriver_LoadSession(System_Guid_BoSSS_Foundation_IO_IDatabaseInfo)_sessionId 'BoSSS.Foundation.IO.DatabaseDriver.LoadSession(System.Guid, BoSSS.Foundation.IO.IDatabaseInfo).sessionId') from the given<br/>[database](DatabaseDriver_LoadSession__eeE0OKvX+U8K0DaS61JIw.md#BoSSS_Foundation_IO_DatabaseDriver_LoadSession(System_Guid_BoSSS_Foundation_IO_IDatabaseInfo)_database 'BoSSS.Foundation.IO.DatabaseDriver.LoadSession(System.Guid, BoSSS.Foundation.IO.IDatabaseInfo).database').<br/> |
| [LoadTimestepInfo(Guid, ISessionInfo, IDatabaseInfo)](DatabaseDriver_LoadTimestepInfo_0W98aPQi0e+Efp9Q2Y_R0A.md 'BoSSS.Foundation.IO.DatabaseDriver.LoadTimestepInfo(System.Guid, BoSSS.Foundation.IO.ISessionInfo, BoSSS.Foundation.IO.IDatabaseInfo)') | loads a single [TimestepInfo](TimestepInfo.md 'BoSSS.Foundation.IO.TimestepInfo')-object from the database.<br/> |
| [LoadTimestepInfo&lt;T&gt;(Guid, ISessionInfo, IDatabaseInfo)](DatabaseDriver_LoadTimestepInfo_r+pM0Du+QWXmBn3GGZfUoA.md 'BoSSS.Foundation.IO.DatabaseDriver.LoadTimestepInfo&lt;T&gt;(System.Guid, BoSSS.Foundation.IO.ISessionInfo, BoSSS.Foundation.IO.IDatabaseInfo)') | loads a single [TimestepInfo](TimestepInfo.md 'BoSSS.Foundation.IO.TimestepInfo')-object from the database.<br/> |
| [LoadVector&lt;T&gt;(Guid, Partitioning)](DatabaseDriver_LoadVector_U9mZkAZ6YkfK3ayOAxZ7+w.md 'BoSSS.Foundation.IO.DatabaseDriver.LoadVector&lt;T&gt;(System.Guid, ilPSP.Partitioning)') | Loads a vector from the database<br/> |
| [RemoveTimestepGuid(Guid, Guid)](DatabaseDriver_RemoveTimestepGuid_07SshErJbzn+O0braOQplw.md 'BoSSS.Foundation.IO.DatabaseDriver.RemoveTimestepGuid(System.Guid, System.Guid)') | Removes the given [timestepGuid](DatabaseDriver_RemoveTimestepGuid_07SshErJbzn+O0braOQplw.md#BoSSS_Foundation_IO_DatabaseDriver_RemoveTimestepGuid(System_Guid_System_Guid)_timestepGuid 'BoSSS.Foundation.IO.DatabaseDriver.RemoveTimestepGuid(System.Guid, System.Guid).timestepGuid') from the<br/>time-step log for the given [sessionGuid](DatabaseDriver_RemoveTimestepGuid_07SshErJbzn+O0braOQplw.md#BoSSS_Foundation_IO_DatabaseDriver_RemoveTimestepGuid(System_Guid_System_Guid)_sessionGuid 'BoSSS.Foundation.IO.DatabaseDriver.RemoveTimestepGuid(System.Guid, System.Guid).sessionGuid') |
| [SaveGrid(IGrid, IDatabaseInfo)](DatabaseDriver_SaveGrid_uwCHb5MTWKaQy5hXb1_PoQ.md 'BoSSS.Foundation.IO.DatabaseDriver.SaveGrid(BoSSS.Foundation.Grid.IGrid, BoSSS.Foundation.IO.IDatabaseInfo)') | Saves the given grid object to the database;<br/> |
| [SaveGridIfUnique(IGrid, bool, IDatabaseInfo)](DatabaseDriver_SaveGridIfUnique_jFEsDC9RtJSDhn6_vkG0Zw.md 'BoSSS.Foundation.IO.DatabaseDriver.SaveGridIfUnique(BoSSS.Foundation.Grid.IGrid, bool, BoSSS.Foundation.IO.IDatabaseInfo)') | Searches for an equivalent grid in the database and, if none is found<br/>saves a grid object to the database.<br/> |
| [SaveSessionInfo(ISessionInfo)](DatabaseDriver_SaveSessionInfo_pOoaqnUAs2yuItv4fMGA9A.md 'BoSSS.Foundation.IO.DatabaseDriver.SaveSessionInfo(BoSSS.Foundation.IO.ISessionInfo)') | Saves a session info object to a file on the disk.<br/> |
| [SaveTimestep(TimestepInfo)](DatabaseDriver_SaveTimestep_G4yMusfhP6Sbad60GyJe5w.md 'BoSSS.Foundation.IO.DatabaseDriver.SaveTimestep(BoSSS.Foundation.IO.TimestepInfo)') | Saves a time-step to the database's persistent memory.<br/> |
| [SaveVector&lt;T&gt;(IList&lt;T&gt;, Guid)](DatabaseDriver_SaveVector_AwXVTP4pZo8pCVD9Vi8Wxg.md 'BoSSS.Foundation.IO.DatabaseDriver.SaveVector&lt;T&gt;(System.Collections.Generic.IList&lt;T&gt;, System.Guid)') | saves a vector to the database, under a specified Guid<br/> |
| [SaveVector&lt;T&gt;(IList&lt;T&gt;)](DatabaseDriver_SaveVector_GVBM0Dm9R8cpr2CNfbZSgA.md 'BoSSS.Foundation.IO.DatabaseDriver.SaveVector&lt;T&gt;(System.Collections.Generic.IList&lt;T&gt;)') | Saves a vector to the database, allocating a GUID automatically.<br/> |
