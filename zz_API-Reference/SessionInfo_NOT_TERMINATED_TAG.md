#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.IO](BoSSS_Foundation_IO.md 'BoSSS.Foundation.IO').[SessionInfo](SessionInfo.md 'BoSSS.Foundation.IO.SessionInfo')
## SessionInfo.NOT_TERMINATED_TAG Field
Tag to mark crashed **and** currently running sessions in the database.  
It (should be) automatically added to each session at startup  
and removed if the application terminates correctly, i.e. without exceptions or such stuff, you know.  
```csharp
public const string NOT_TERMINATED_TAG = NotTerminated;
```
#### Field Value
[System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')
