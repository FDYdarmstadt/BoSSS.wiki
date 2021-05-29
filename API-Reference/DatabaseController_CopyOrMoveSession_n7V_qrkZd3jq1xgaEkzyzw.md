#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.IO](BoSSS_Foundation_IO.md 'BoSSS.Foundation.IO').[DatabaseController](DatabaseController.md 'BoSSS.Foundation.IO.DatabaseController')
## DatabaseController.CopyOrMoveSession(ISessionInfo, IDatabaseInfo, bool) Method
Copies or moves a session to another database.  
```csharp
private BoSSS.Foundation.IO.ISessionInfo CopyOrMoveSession(BoSSS.Foundation.IO.ISessionInfo session, BoSSS.Foundation.IO.IDatabaseInfo dest, bool copy);
```
#### Parameters
<a name='BoSSS_Foundation_IO_DatabaseController_CopyOrMoveSession(BoSSS_Foundation_IO_ISessionInfo_BoSSS_Foundation_IO_IDatabaseInfo_bool)_session'></a>
`session` [ISessionInfo](ISessionInfo.md 'BoSSS.Foundation.IO.ISessionInfo')  
Session to be moved.
  
<a name='BoSSS_Foundation_IO_DatabaseController_CopyOrMoveSession(BoSSS_Foundation_IO_ISessionInfo_BoSSS_Foundation_IO_IDatabaseInfo_bool)_dest'></a>
`dest` [IDatabaseInfo](IDatabaseInfo.md 'BoSSS.Foundation.IO.IDatabaseInfo')  
Destination database.
  
<a name='BoSSS_Foundation_IO_DatabaseController_CopyOrMoveSession(BoSSS_Foundation_IO_ISessionInfo_BoSSS_Foundation_IO_IDatabaseInfo_bool)_copy'></a>
`copy` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
true, if the session is to be copied;   
            false if the session should be moved.
  
#### Returns
[ISessionInfo](ISessionInfo.md 'BoSSS.Foundation.IO.ISessionInfo')  
An ISessionInfo object of the copied/moved session.
