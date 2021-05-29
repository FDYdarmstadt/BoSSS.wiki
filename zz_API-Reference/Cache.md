#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Caching](BoSSS_Foundation_Caching.md 'BoSSS.Foundation.Caching')
## Cache Class
Cache for almost everything. All kinds of cache-logic objects  
may place their numerical results here and can have temy back, if they are not thrown away.  
```csharp
public static class Cache
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; Cache  

| Fields | |
| :--- | :--- |
| [RefCounter](Cache_RefCounter.md 'BoSSS.Foundation.Caching.Cache.RefCounter') | Reference counter<br/> |

| Properties | |
| :--- | :--- |
| [Hits](Cache_Hits.md 'BoSSS.Foundation.Caching.Cache.Hits') | Number of cache hits.<br/> |
| [MaxMem](Cache_MaxMem.md 'BoSSS.Foundation.Caching.Cache.MaxMem') | Maximal memory, in bytes, which is used for caching.<br/> |
| [Misses](Cache_Misses.md 'BoSSS.Foundation.Caching.Cache.Misses') | Number of cache misses.<br/> |
| [Strategy](Cache_Strategy.md 'BoSSS.Foundation.Caching.Cache.Strategy') | Caching strategy; may affect performance, or not.<br/> |

| Methods | |
| :--- | :--- |
| [CacheItem(object, int)](Cache_CacheItem_W8FE+AJcWUEtl7ip0fzSgA.md 'BoSSS.Foundation.Caching.Cache.CacheItem(object, int)') | Caches some object [Item](Cache_CacheItem_W8FE+AJcWUEtl7ip0fzSgA.md#BoSSS_Foundation_Caching_Cache_CacheItem(object_int)_Item 'BoSSS.Foundation.Caching.Cache.CacheItem(object, int).Item').<br/> |
| [ClearCache()](Cache_ClearCache().md 'BoSSS.Foundation.Caching.Cache.ClearCache()') | Empties the cache, resets statistics.<br/> |
| [ForgetItem(ulong)](Cache_ForgetItem_m4nexpLU+xUDERKmjRCQGQ.md 'BoSSS.Foundation.Caching.Cache.ForgetItem(ulong)') | Removes some cached item from the cache.<br/> |
| [GetItem(ulong)](Cache_GetItem_d71hlOPIyznOQXtx0dqdtg.md 'BoSSS.Foundation.Caching.Cache.GetItem(ulong)') | Returns the item stored under reference [Reference](Cache_GetItem_d71hlOPIyznOQXtx0dqdtg.md#BoSSS_Foundation_Caching_Cache_GetItem(ulong)_Reference 'BoSSS.Foundation.Caching.Cache.GetItem(ulong).Reference')<br/>-- or --<br/>null, if the object has been removed from the cache.<br/> |
| [IsAlive(ulong)](Cache_IsAlive_wCtDlchXv4ikrZiF5T_G0Q.md 'BoSSS.Foundation.Caching.Cache.IsAlive(ulong)') | Returns true if the item stored under reference [Reference](Cache_IsAlive_wCtDlchXv4ikrZiF5T_G0Q.md#BoSSS_Foundation_Caching_Cache_IsAlive(ulong)_Reference 'BoSSS.Foundation.Caching.Cache.IsAlive(ulong).Reference') is still present in the cache, false otherwise.<br/>In contrast to [GetItem(ulong)](Cache_GetItem_d71hlOPIyznOQXtx0dqdtg.md 'BoSSS.Foundation.Caching.Cache.GetItem(ulong)'), this is cheaper and does not affect cache statistics.<br/> |
| [ResetCache()](Cache_ResetCache().md 'BoSSS.Foundation.Caching.Cache.ResetCache()') | Empties the cache, resets statistics.<br/> |
