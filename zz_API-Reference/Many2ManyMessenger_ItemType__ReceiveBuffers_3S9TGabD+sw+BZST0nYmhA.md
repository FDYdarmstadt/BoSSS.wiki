#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Comm](BoSSS_Foundation_Comm.md 'BoSSS.Foundation.Comm').[Many2ManyMessenger&lt;ItemType&gt;](Many2ManyMessenger_ItemType_.md 'BoSSS.Foundation.Comm.Many2ManyMessenger&lt;ItemType&gt;')
## Many2ManyMessenger&lt;ItemType&gt;.ReceiveBuffers(int) Method
returns the receive buffer for data from the [SourceProcessor](Many2ManyMessenger_ItemType__ReceiveBuffers_3S9TGabD+sw+BZST0nYmhA.md#BoSSS_Foundation_Comm_Many2ManyMessenger_ItemType__ReceiveBuffers(int)_SourceProcessor 'BoSSS.Foundation.Comm.Many2ManyMessenger&lt;ItemType&gt;.ReceiveBuffers(int).SourceProcessor')'th MPI-process;  
if no communication path has been set (ANOTHER process has to do that by calling [SetCommPath(int, int)](Many2ManyMessenger_ItemType__SetCommPath_CqQzUOkclgooZeU2zyr0zw.md 'BoSSS.Foundation.Comm.Many2ManyMessenger&lt;ItemType&gt;.SetCommPath(int, int)'))   
for the specified processor to this processor,  
the buffer is null;  
The buffers are not available before [CommitCommPaths()](Many2ManyMessenger_ItemType__CommitCommPaths().md 'BoSSS.Foundation.Comm.Many2ManyMessenger&lt;ItemType&gt;.CommitCommPaths()') has been called;  
```csharp
public BoSSS.Foundation.Comm.Many2ManyMessenger<ItemType>.Buffer ReceiveBuffers(int SourceProcessor);
```
#### Parameters
<a name='BoSSS_Foundation_Comm_Many2ManyMessenger_ItemType__ReceiveBuffers(int)_SourceProcessor'></a>
`SourceProcessor` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
#### Returns
[BoSSS.Foundation.Comm.Many2ManyMessenger.Buffer&lt;](Many2ManyMessenger_ItemType__Buffer.md 'BoSSS.Foundation.Comm.Many2ManyMessenger&lt;ItemType&gt;.Buffer')[ItemType](Many2ManyMessenger_ItemType_.md#BoSSS_Foundation_Comm_Many2ManyMessenger_ItemType__ItemType 'BoSSS.Foundation.Comm.Many2ManyMessenger&lt;ItemType&gt;.ItemType')[&gt;](Many2ManyMessenger_ItemType__Buffer.md 'BoSSS.Foundation.Comm.Many2ManyMessenger&lt;ItemType&gt;.Buffer')  
