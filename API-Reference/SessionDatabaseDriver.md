#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.IO](BoSSS_Foundation_IO.md 'BoSSS.Foundation.IO')
## SessionDatabaseDriver Class
```csharp
internal class SessionDatabaseDriver : BoSSS.Foundation.IO.MPIProcess,
System.IDisposable
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; [MPIProcess](MPIProcess.md 'BoSSS.Foundation.IO.MPIProcess') &#129106; SessionDatabaseDriver  

Implements [System.IDisposable](https://docs.microsoft.com/en-us/dotnet/api/System.IDisposable 'System.IDisposable')  

| Methods | |
| :--- | :--- |
| [CreateNewSession(IDatabaseInfo)](SessionDatabaseDriver_CreateNewSession_KUA+N411E0Rj3yva3mrR8A.md 'BoSSS.Foundation.IO.SessionDatabaseDriver.CreateNewSession(BoSSS.Foundation.IO.IDatabaseInfo)') | Creates a new session;<br/> |
| [GetSessionDirectory(ISessionInfo)](SessionDatabaseDriver_GetSessionDirectory_j_YmHMFkSC2Z_2MbN1wFQQ.md 'BoSSS.Foundation.IO.SessionDatabaseDriver.GetSessionDirectory(BoSSS.Foundation.IO.ISessionInfo)') | Retrieves the directory where the files for the selected<br/>[session](SessionDatabaseDriver_GetSessionDirectory_j_YmHMFkSC2Z_2MbN1wFQQ.md#BoSSS_Foundation_IO_SessionDatabaseDriver_GetSessionDirectory(BoSSS_Foundation_IO_ISessionInfo)_session 'BoSSS.Foundation.IO.SessionDatabaseDriver.GetSessionDirectory(BoSSS.Foundation.IO.ISessionInfo).session') are stored.<br/> |
| [LoadSession(Guid, IDatabaseInfo)](SessionDatabaseDriver_LoadSession_DmIG7Q7TAHsPjj9_08yz+g.md 'BoSSS.Foundation.IO.SessionDatabaseDriver.LoadSession(System.Guid, BoSSS.Foundation.IO.IDatabaseInfo)') | Loads the given [sessionId](SessionDatabaseDriver_LoadSession_DmIG7Q7TAHsPjj9_08yz+g.md#BoSSS_Foundation_IO_SessionDatabaseDriver_LoadSession(System_Guid_BoSSS_Foundation_IO_IDatabaseInfo)_sessionId 'BoSSS.Foundation.IO.SessionDatabaseDriver.LoadSession(System.Guid, BoSSS.Foundation.IO.IDatabaseInfo).sessionId') from the given<br/>[database](SessionDatabaseDriver_LoadSession_DmIG7Q7TAHsPjj9_08yz+g.md#BoSSS_Foundation_IO_SessionDatabaseDriver_LoadSession(System_Guid_BoSSS_Foundation_IO_IDatabaseInfo)_database 'BoSSS.Foundation.IO.SessionDatabaseDriver.LoadSession(System.Guid, BoSSS.Foundation.IO.IDatabaseInfo).database').<br/> |
| [SaveSessionInfo(ISessionInfo)](SessionDatabaseDriver_SaveSessionInfo_HmpVsTQWX8zZXpKyAyR8tw.md 'BoSSS.Foundation.IO.SessionDatabaseDriver.SaveSessionInfo(BoSSS.Foundation.IO.ISessionInfo)') | Saves a session info object to a file on the disk.<br/> |
