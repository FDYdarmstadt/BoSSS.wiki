#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Caching](BoSSS_Foundation_Caching.md 'BoSSS.Foundation.Caching').[Cache](Cache.md 'BoSSS.Foundation.Caching.Cache')
## Cache.IsAlive(ulong) Method
Returns true if the item stored under reference [Reference](Cache_IsAlive_wCtDlchXv4ikrZiF5T_G0Q.md#BoSSS_Foundation_Caching_Cache_IsAlive(ulong)_Reference 'BoSSS.Foundation.Caching.Cache.IsAlive(ulong).Reference') is still present in the cache, false otherwise.  
In contrast to [GetItem(ulong)](Cache_GetItem_d71hlOPIyznOQXtx0dqdtg.md 'BoSSS.Foundation.Caching.Cache.GetItem(ulong)'), this is cheaper and does not affect cache statistics.  
```csharp
public static bool IsAlive(ulong Reference);
```
#### Parameters
<a name='BoSSS_Foundation_Caching_Cache_IsAlive(ulong)_Reference'></a>
`Reference` [System.UInt64](https://docs.microsoft.com/en-us/dotnet/api/System.UInt64 'System.UInt64')  
  
#### Returns
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
