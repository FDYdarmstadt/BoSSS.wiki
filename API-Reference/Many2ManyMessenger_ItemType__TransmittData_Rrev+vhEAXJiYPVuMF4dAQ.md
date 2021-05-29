#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Comm](BoSSS_Foundation_Comm.md 'BoSSS.Foundation.Comm').[Many2ManyMessenger&lt;ItemType&gt;](Many2ManyMessenger_ItemType_.md 'BoSSS.Foundation.Comm.Many2ManyMessenger&lt;ItemType&gt;')
## Many2ManyMessenger&lt;ItemType&gt;.TransmittData(int) Method
transmission procedure, 2nd phase, multiple calls;  
calls must exactly match the comm paths which were set up by  
calling [SetCommPath(int, int)](Many2ManyMessenger_ItemType__SetCommPath_CqQzUOkclgooZeU2zyr0zw.md 'BoSSS.Foundation.Comm.Many2ManyMessenger&lt;ItemType&gt;.SetCommPath(int, int)');  
After all data items have ben set, a call to [FinishBlocking()](Many2ManyMessenger_ItemType__FinishBlocking().md 'BoSSS.Foundation.Comm.Many2ManyMessenger&lt;ItemType&gt;.FinishBlocking()')  
completes the data transmission;  
This method ONLY initiates the transmission procedure, the data to transmit must be set  
by manipulating the send buffers;  
```csharp
public void TransmittData(int TargetProcRank);
```
#### Parameters
<a name='BoSSS_Foundation_Comm_Many2ManyMessenger_ItemType__TransmittData(int)_TargetProcRank'></a>
`TargetProcRank` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
index of target process
  
