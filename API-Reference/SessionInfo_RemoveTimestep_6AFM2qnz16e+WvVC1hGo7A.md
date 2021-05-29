#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.IO](BoSSS_Foundation_IO.md 'BoSSS.Foundation.IO').[SessionInfo](SessionInfo.md 'BoSSS.Foundation.IO.SessionInfo')
## SessionInfo.RemoveTimestep(Guid) Method
added to support deleting time-steps form a session during computation  
(e.g. one wants to save only every 10000th time-step, but still have the latest 3 available for BDF-restart)  
```csharp
public void RemoveTimestep(System.Guid g);
```
#### Parameters
<a name='BoSSS_Foundation_IO_SessionInfo_RemoveTimestep(System_Guid)_g'></a>
`g` [System.Guid](https://docs.microsoft.com/en-us/dotnet/api/System.Guid 'System.Guid')  
  
