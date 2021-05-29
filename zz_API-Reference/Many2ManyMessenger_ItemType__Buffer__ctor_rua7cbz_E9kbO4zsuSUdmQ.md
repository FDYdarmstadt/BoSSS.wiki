#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Comm](BoSSS_Foundation_Comm.md 'BoSSS.Foundation.Comm').[Many2ManyMessenger&lt;ItemType&gt;](Many2ManyMessenger_ItemType_.md 'BoSSS.Foundation.Comm.Many2ManyMessenger&lt;ItemType&gt;').[Buffer](Many2ManyMessenger_ItemType__Buffer.md 'BoSSS.Foundation.Comm.Many2ManyMessenger&lt;ItemType&gt;.Buffer')
## Many2ManyMessenger&lt;ItemType&gt;.Buffer.Buffer(Many2ManyMessenger&lt;ItemType&gt;, bool, int) Constructor
constructor;  
Cannot be called before communication paths of [owner](Many2ManyMessenger_ItemType__Buffer__ctor_rua7cbz_E9kbO4zsuSUdmQ.md#BoSSS_Foundation_Comm_Many2ManyMessenger_ItemType__Buffer_Buffer(BoSSS_Foundation_Comm_Many2ManyMessenger_ItemType__bool_int)_owner 'BoSSS.Foundation.Comm.Many2ManyMessenger&lt;ItemType&gt;.Buffer.Buffer(BoSSS.Foundation.Comm.Many2ManyMessenger&lt;ItemType&gt;, bool, int).owner') are committed  
([CommitCommPaths()](Many2ManyMessenger_ItemType__CommitCommPaths().md 'BoSSS.Foundation.Comm.Many2ManyMessenger&lt;ItemType&gt;.CommitCommPaths()'));  
```csharp
internal Buffer(BoSSS.Foundation.Comm.Many2ManyMessenger<ItemType> owner, bool ReceiveOrTransmit, int ProcRank);
```
#### Parameters
<a name='BoSSS_Foundation_Comm_Many2ManyMessenger_ItemType__Buffer_Buffer(BoSSS_Foundation_Comm_Many2ManyMessenger_ItemType__bool_int)_owner'></a>
`owner` [BoSSS.Foundation.Comm.Many2ManyMessenger&lt;](Many2ManyMessenger_ItemType_.md 'BoSSS.Foundation.Comm.Many2ManyMessenger&lt;ItemType&gt;')[ItemType](Many2ManyMessenger_ItemType__Buffer.md#BoSSS_Foundation_Comm_Many2ManyMessenger_ItemType__Buffer_ItemType 'BoSSS.Foundation.Comm.Many2ManyMessenger&lt;ItemType&gt;.Buffer.ItemType')[&gt;](Many2ManyMessenger_ItemType_.md 'BoSSS.Foundation.Comm.Many2ManyMessenger&lt;ItemType&gt;')  
  
<a name='BoSSS_Foundation_Comm_Many2ManyMessenger_ItemType__Buffer_Buffer(BoSSS_Foundation_Comm_Many2ManyMessenger_ItemType__bool_int)_ReceiveOrTransmit'></a>
`ReceiveOrTransmit` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
true: a receive buffer  
false: a transmit (or send) buffer  
  
<a name='BoSSS_Foundation_Comm_Many2ManyMessenger_ItemType__Buffer_Buffer(BoSSS_Foundation_Comm_Many2ManyMessenger_ItemType__bool_int)_ProcRank'></a>
`ProcRank` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
