#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.IO](BoSSS_Foundation_IO.md 'BoSSS.Foundation.IO').[IDatabaseDriver](IDatabaseDriver.md 'BoSSS.Foundation.IO.IDatabaseDriver')
## IDatabaseDriver.GetTimestepGuids(Guid) Method
Gathers all time-step IDs of a session.  
```csharp
System.Collections.Generic.IEnumerable<System.Guid> GetTimestepGuids(System.Guid sessionGuid);
```
#### Parameters
<a name='BoSSS_Foundation_IO_IDatabaseDriver_GetTimestepGuids(System_Guid)_sessionGuid'></a>
`sessionGuid` [System.Guid](https://docs.microsoft.com/en-us/dotnet/api/System.Guid 'System.Guid')  
ID of the session.
  
#### Returns
[System.Collections.Generic.IEnumerable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')[System.Guid](https://docs.microsoft.com/en-us/dotnet/api/System.Guid 'System.Guid')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')  
A collection of th session's time-step IDs.
