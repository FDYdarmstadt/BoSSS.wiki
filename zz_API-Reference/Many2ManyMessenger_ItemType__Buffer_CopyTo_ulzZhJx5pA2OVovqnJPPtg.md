#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Comm](BoSSS_Foundation_Comm.md 'BoSSS.Foundation.Comm').[Many2ManyMessenger&lt;ItemType&gt;](Many2ManyMessenger_ItemType_.md 'BoSSS.Foundation.Comm.Many2ManyMessenger&lt;ItemType&gt;').[Buffer](Many2ManyMessenger_ItemType__Buffer.md 'BoSSS.Foundation.Comm.Many2ManyMessenger&lt;ItemType&gt;.Buffer')
## Many2ManyMessenger&lt;ItemType&gt;.Buffer.CopyTo(ItemType[], int, int, int) Method
copys [len](Many2ManyMessenger_ItemType__Buffer_CopyTo_ulzZhJx5pA2OVovqnJPPtg.md#BoSSS_Foundation_Comm_Many2ManyMessenger_ItemType__Buffer_CopyTo(ItemType___int_int_int)_len 'BoSSS.Foundation.Comm.Many2ManyMessenger&lt;ItemType&gt;.Buffer.CopyTo(ItemType[], int, int, int).len') items form this buffer, starting at index [srcOffset](Many2ManyMessenger_ItemType__Buffer_CopyTo_ulzZhJx5pA2OVovqnJPPtg.md#BoSSS_Foundation_Comm_Many2ManyMessenger_ItemType__Buffer_CopyTo(ItemType___int_int_int)_srcOffset 'BoSSS.Foundation.Comm.Many2ManyMessenger&lt;ItemType&gt;.Buffer.CopyTo(ItemType[], int, int, int).srcOffset')  
into [array](Many2ManyMessenger_ItemType__Buffer_CopyTo_ulzZhJx5pA2OVovqnJPPtg.md#BoSSS_Foundation_Comm_Many2ManyMessenger_ItemType__Buffer_CopyTo(ItemType___int_int_int)_array 'BoSSS.Foundation.Comm.Many2ManyMessenger&lt;ItemType&gt;.Buffer.CopyTo(ItemType[], int, int, int).array'), starting at index [arrayIndex](Many2ManyMessenger_ItemType__Buffer_CopyTo_ulzZhJx5pA2OVovqnJPPtg.md#BoSSS_Foundation_Comm_Many2ManyMessenger_ItemType__Buffer_CopyTo(ItemType___int_int_int)_arrayIndex 'BoSSS.Foundation.Comm.Many2ManyMessenger&lt;ItemType&gt;.Buffer.CopyTo(ItemType[], int, int, int).arrayIndex')
```csharp
internal void CopyTo(ItemType[] array, int arrayIndex, int len, int srcOffset);
```
#### Parameters
<a name='BoSSS_Foundation_Comm_Many2ManyMessenger_ItemType__Buffer_CopyTo(ItemType___int_int_int)_array'></a>
`array` [ItemType](Many2ManyMessenger_ItemType__Buffer.md#BoSSS_Foundation_Comm_Many2ManyMessenger_ItemType__Buffer_ItemType 'BoSSS.Foundation.Comm.Many2ManyMessenger&lt;ItemType&gt;.Buffer.ItemType')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
  
<a name='BoSSS_Foundation_Comm_Many2ManyMessenger_ItemType__Buffer_CopyTo(ItemType___int_int_int)_arrayIndex'></a>
`arrayIndex` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
offset into [array](Many2ManyMessenger_ItemType__Buffer_CopyTo_ulzZhJx5pA2OVovqnJPPtg.md#BoSSS_Foundation_Comm_Many2ManyMessenger_ItemType__Buffer_CopyTo(ItemType___int_int_int)_array 'BoSSS.Foundation.Comm.Many2ManyMessenger&lt;ItemType&gt;.Buffer.CopyTo(ItemType[], int, int, int).array')
  
<a name='BoSSS_Foundation_Comm_Many2ManyMessenger_ItemType__Buffer_CopyTo(ItemType___int_int_int)_len'></a>
`len` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
number of items to copy
  
<a name='BoSSS_Foundation_Comm_Many2ManyMessenger_ItemType__Buffer_CopyTo(ItemType___int_int_int)_srcOffset'></a>
`srcOffset` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
offset into this array
  
