#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Comm](BoSSS_Foundation_Comm.md 'BoSSS.Foundation.Comm').[Many2ManyMessenger&lt;ItemType&gt;](Many2ManyMessenger_ItemType_.md 'BoSSS.Foundation.Comm.Many2ManyMessenger&lt;ItemType&gt;')
## Many2ManyMessenger&lt;ItemType&gt;.m_NoOfItemsMultiplyer Field
The number of items for each communication path which were specified by   
calling [SetCommPath(int, int)](Many2ManyMessenger_ItemType__SetCommPath_CqQzUOkclgooZeU2zyr0zw.md 'BoSSS.Foundation.Comm.Many2ManyMessenger&lt;ItemType&gt;.SetCommPath(int, int)') is multiplied with this number to get  
the actual number of items to sent/receive.  
this number must be the same in all processes, otherwise the behavior is undefined  
- the implementation doesn't checks for that;  
```csharp
private int m_NoOfItemsMultiplyer;
```
#### Field Value
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')
