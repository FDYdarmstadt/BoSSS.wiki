#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.IO](BoSSS_Foundation_IO.md 'BoSSS.Foundation.IO').[DatabaseController](DatabaseController.md 'BoSSS.Foundation.IO.DatabaseController')
## DatabaseController.GetSessionInfo(Guid) Method
Obtains the session information associated with the given  
[sessionID](DatabaseController_GetSessionInfo_TcunSjfGsRgl_+AWITABhA.md#BoSSS_Foundation_IO_DatabaseController_GetSessionInfo(System_Guid)_sessionID 'BoSSS.Foundation.IO.DatabaseController.GetSessionInfo(System.Guid).sessionID') through deserialization.  
```csharp
public BoSSS.Foundation.IO.ISessionInfo GetSessionInfo(System.Guid sessionID);
```
#### Parameters
<a name='BoSSS_Foundation_IO_DatabaseController_GetSessionInfo(System_Guid)_sessionID'></a>
`sessionID` [System.Guid](https://docs.microsoft.com/en-us/dotnet/api/System.Guid 'System.Guid')  
The id of the requested session  
  
#### Returns
[ISessionInfo](ISessionInfo.md 'BoSSS.Foundation.IO.ISessionInfo')  
A lightweight representation of the session.

Implements [GetSessionInfo(Guid)](IDatabaseController_GetSessionInfo_ajek3V3cNKYisZez_xNZbA.md 'BoSSS.Foundation.IO.IDatabaseController.GetSessionInfo(System.Guid)')  
