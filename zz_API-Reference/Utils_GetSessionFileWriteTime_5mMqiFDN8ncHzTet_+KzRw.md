#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.IO](BoSSS_Foundation_IO.md 'BoSSS.Foundation.IO').[Utils](Utils.md 'BoSSS.Foundation.IO.Utils')
## Utils.GetSessionFileWriteTime(ISessionInfo) Method
Retrieves the write time of a physical file associated with an  
ISessionInfo object.  
```csharp
public static System.DateTime GetSessionFileWriteTime(BoSSS.Foundation.IO.ISessionInfo session);
```
#### Parameters
<a name='BoSSS_Foundation_IO_Utils_GetSessionFileWriteTime(BoSSS_Foundation_IO_ISessionInfo)_session'></a>
`session` [ISessionInfo](ISessionInfo.md 'BoSSS.Foundation.IO.ISessionInfo')  
The session in question.
  
#### Returns
[System.DateTime](https://docs.microsoft.com/en-us/dotnet/api/System.DateTime 'System.DateTime')  
The last time the file has been written to disk.
