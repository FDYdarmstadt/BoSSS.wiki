#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.IO](BoSSS_Foundation_IO.md 'BoSSS.Foundation.IO').[DatabaseDriver](DatabaseDriver.md 'BoSSS.Foundation.IO.DatabaseDriver')
## DatabaseDriver.GetTimestepGuids(Guid) Method
Gathers all time-step IDs of a session.  
```csharp
public System.Collections.Generic.IEnumerable<System.Guid> GetTimestepGuids(System.Guid sessionGuid);
```
#### Parameters
<a name='BoSSS_Foundation_IO_DatabaseDriver_GetTimestepGuids(System_Guid)_sessionGuid'></a>
`sessionGuid` [System.Guid](https://docs.microsoft.com/en-us/dotnet/api/System.Guid 'System.Guid')  
ID of the session.
  
#### Returns
[System.Collections.Generic.IEnumerable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')[System.Guid](https://docs.microsoft.com/en-us/dotnet/api/System.Guid 'System.Guid')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')  
A collection of th session's timestep IDs.

Implements [GetTimestepGuids(Guid)](IDatabaseDriver_GetTimestepGuids_pF4Hj3XHTv+azinCfDeJkA.md 'BoSSS.Foundation.IO.IDatabaseDriver.GetTimestepGuids(System.Guid)')  
