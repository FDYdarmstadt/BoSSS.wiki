#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Comm](BoSSS_Foundation_Comm.md 'BoSSS.Foundation.Comm').[Many2ManyMessenger&lt;ItemType&gt;](Many2ManyMessenger_ItemType_.md 'BoSSS.Foundation.Comm.Many2ManyMessenger&lt;ItemType&gt;').[Buffer](Many2ManyMessenger_ItemType__Buffer.md 'BoSSS.Foundation.Comm.Many2ManyMessenger&lt;ItemType&gt;.Buffer')
## Many2ManyMessenger&lt;ItemType&gt;.Buffer.this[int] Property
set/get one item;  
causes some overhead - use [CopyTo(ItemType[], int)](Many2ManyMessenger_ItemType__Buffer_CopyTo_OwxVubOzQ8I2T4jn_4aAOg.md 'BoSSS.Foundation.Comm.Many2ManyMessenger&lt;ItemType&gt;.Buffer.CopyTo(ItemType[], int)') and [CopyFrom(ItemType[], int)](Many2ManyMessenger_ItemType__Buffer_CopyFrom_3a0yzS+pMMZ8lKRxjMWSxA.md 'BoSSS.Foundation.Comm.Many2ManyMessenger&lt;ItemType&gt;.Buffer.CopyFrom(ItemType[], int)') to avoid that;  
```csharp
public ItemType this[int index] { get; set; }
```
#### Parameters
<a name='BoSSS_Foundation_Comm_Many2ManyMessenger_ItemType__Buffer_this_int__index'></a>
`index` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
zero-based index
  
#### Property Value
[ItemType](Many2ManyMessenger_ItemType__Buffer.md#BoSSS_Foundation_Comm_Many2ManyMessenger_ItemType__Buffer_ItemType 'BoSSS.Foundation.Comm.Many2ManyMessenger&lt;ItemType&gt;.Buffer.ItemType')

Implements [this[int]](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IList-1.Item#System_Collections_Generic_IList_1_Item_System_Int32_ 'System.Collections.Generic.IList`1.Item(System.Int32)')  
