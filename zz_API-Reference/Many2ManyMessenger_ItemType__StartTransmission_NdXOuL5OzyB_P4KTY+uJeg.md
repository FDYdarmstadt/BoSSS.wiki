#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Comm](BoSSS_Foundation_Comm.md 'BoSSS.Foundation.Comm').[Many2ManyMessenger&lt;ItemType&gt;](Many2ManyMessenger_ItemType_.md 'BoSSS.Foundation.Comm.Many2ManyMessenger&lt;ItemType&gt;')
## Many2ManyMessenger&lt;ItemType&gt;.StartTransmission(int) Method
transmission procedure, 1st phase;  
makes everything ready to transmit data, which is done  
by calling to [TransmittData(int)](Many2ManyMessenger_ItemType__TransmittData_Rrev+vhEAXJiYPVuMF4dAQ.md 'BoSSS.Foundation.Comm.Many2ManyMessenger&lt;ItemType&gt;.TransmittData(int)')
```csharp
public void StartTransmission(int NoOfItemsMultiplyer);
```
#### Parameters
<a name='BoSSS_Foundation_Comm_Many2ManyMessenger_ItemType__StartTransmission(int)_NoOfItemsMultiplyer'></a>
`NoOfItemsMultiplyer` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
The number of items for each communication path which were specifyed by   
calling [SetCommPath(int, int)](Many2ManyMessenger_ItemType__SetCommPath_CqQzUOkclgooZeU2zyr0zw.md 'BoSSS.Foundation.Comm.Many2ManyMessenger&lt;ItemType&gt;.SetCommPath(int, int)') is multiplyed with this number to get  
the actual number of items to sent/receive.  
this number must be the same in all processes, otherwise the behavior is undefined  
- the implementation doesn't checks for that;  
  
