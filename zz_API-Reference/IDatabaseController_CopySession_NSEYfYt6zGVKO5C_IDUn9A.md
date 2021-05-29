#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.IO](BoSSS_Foundation_IO.md 'BoSSS.Foundation.IO').[IDatabaseController](IDatabaseController.md 'BoSSS.Foundation.IO.IDatabaseController')
## IDatabaseController.CopySession(ISessionInfo, IDatabaseInfo) Method
Copies a session to another database.  
```csharp
BoSSS.Foundation.IO.ISessionInfo CopySession(BoSSS.Foundation.IO.ISessionInfo session, BoSSS.Foundation.IO.IDatabaseInfo dest);
```
#### Parameters
<a name='BoSSS_Foundation_IO_IDatabaseController_CopySession(BoSSS_Foundation_IO_ISessionInfo_BoSSS_Foundation_IO_IDatabaseInfo)_session'></a>
`session` [ISessionInfo](ISessionInfo.md 'BoSSS.Foundation.IO.ISessionInfo')  
The session to be copied.
  
<a name='BoSSS_Foundation_IO_IDatabaseController_CopySession(BoSSS_Foundation_IO_ISessionInfo_BoSSS_Foundation_IO_IDatabaseInfo)_dest'></a>
`dest` [IDatabaseInfo](IDatabaseInfo.md 'BoSSS.Foundation.IO.IDatabaseInfo')  
The destination database.
  
#### Returns
[ISessionInfo](ISessionInfo.md 'BoSSS.Foundation.IO.ISessionInfo')  
An info object for the session in the destination database.
