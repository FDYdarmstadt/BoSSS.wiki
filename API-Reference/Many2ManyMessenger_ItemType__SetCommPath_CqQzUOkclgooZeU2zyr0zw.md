#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Comm](BoSSS_Foundation_Comm.md 'BoSSS.Foundation.Comm').[Many2ManyMessenger&lt;ItemType&gt;](Many2ManyMessenger_ItemType_.md 'BoSSS.Foundation.Comm.Many2ManyMessenger&lt;ItemType&gt;')
## Many2ManyMessenger&lt;ItemType&gt;.SetCommPath(int, int) Method
setup procedure;  
Informs the messenger that [NoOfItems](Many2ManyMessenger_ItemType__SetCommPath_CqQzUOkclgooZeU2zyr0zw.md#BoSSS_Foundation_Comm_Many2ManyMessenger_ItemType__SetCommPath(int_int)_NoOfItems 'BoSSS.Foundation.Comm.Many2ManyMessenger&lt;ItemType&gt;.SetCommPath(int, int).NoOfItems') items should be transmitted  
 1st function (multiple calls) in the setup process; If all communication paths  
are set, [CommitCommPaths()](Many2ManyMessenger_ItemType__CommitCommPaths().md 'BoSSS.Foundation.Comm.Many2ManyMessenger&lt;ItemType&gt;.CommitCommPaths()') is the next method to call;  
```csharp
public void SetCommPath(int TargetProcRank, int NoOfItems);
```
#### Parameters
<a name='BoSSS_Foundation_Comm_Many2ManyMessenger_ItemType__SetCommPath(int_int)_TargetProcRank'></a>
`TargetProcRank` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
<a name='BoSSS_Foundation_Comm_Many2ManyMessenger_ItemType__SetCommPath(int_int)_NoOfItems'></a>
`NoOfItems` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
