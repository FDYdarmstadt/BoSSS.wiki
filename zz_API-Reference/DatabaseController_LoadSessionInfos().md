#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.IO](BoSSS_Foundation_IO.md 'BoSSS.Foundation.IO').[DatabaseController](DatabaseController.md 'BoSSS.Foundation.IO.DatabaseController')
## DatabaseController.LoadSessionInfos() Method
Retrieves all session info objects of this database through  
deserialization. Strictly intended for populating  
[m_Sessions](DatabaseController_m_Sessions.md 'BoSSS.Foundation.IO.DatabaseController.m_Sessions').  
```csharp
private System.Collections.Generic.IEnumerable<BoSSS.Foundation.IO.ISessionInfo> LoadSessionInfos();
```
#### Returns
[System.Collections.Generic.IEnumerable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')[ISessionInfo](ISessionInfo.md 'BoSSS.Foundation.IO.ISessionInfo')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')  
All session infos stored in the database.
