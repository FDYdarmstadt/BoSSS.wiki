#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Caching](BoSSS_Foundation_Caching.md 'BoSSS.Foundation.Caching')
## CacheStrategy Enum
Options for Different Caching Strategies  
```csharp
public enum CacheStrategy

```
#### Fields
<a name='BoSSS_Foundation_Caching_CacheStrategy_DiscardLeastFrequentlyUsed'></a>
`DiscardLeastFrequentlyUsed` 0  
Cache object with lowest number of accesses will be discadred first.  
  
<a name='BoSSS_Foundation_Caching_CacheStrategy_DiscardLeastRecentyUsed'></a>
`DiscardLeastRecentyUsed` 1  
Cache object wich were not accessed for the longest time will be discarded first.  
  
