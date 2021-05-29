#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Comm](BoSSS_Foundation_Comm.md 'BoSSS.Foundation.Comm').[Many2ManyMessenger&lt;ItemType&gt;](Many2ManyMessenger_ItemType_.md 'BoSSS.Foundation.Comm.Many2ManyMessenger&lt;ItemType&gt;').[Buffer](Many2ManyMessenger_ItemType__Buffer.md 'BoSSS.Foundation.Comm.Many2ManyMessenger&lt;ItemType&gt;.Buffer')
## Many2ManyMessenger&lt;ItemType&gt;.Buffer.CopyFrom(ItemType[], int[], int, int) Method
copys from an (managed) array into the internal unmanaged buffer;  
For each entry i in [arrayIndices](Many2ManyMessenger_ItemType__Buffer_CopyFrom_12wxMfRvnoMoZRsN0cHc4w.md#BoSSS_Foundation_Comm_Many2ManyMessenger_ItemType__Buffer_CopyFrom(ItemType___int___int_int)_arrayIndices 'BoSSS.Foundation.Comm.Many2ManyMessenger&lt;ItemType&gt;.Buffer.CopyFrom(ItemType[], int[], int, int).arrayIndices'), this method  
copies the entries i*[l](Many2ManyMessenger_ItemType__Buffer_CopyFrom_12wxMfRvnoMoZRsN0cHc4w.md#BoSSS_Foundation_Comm_Many2ManyMessenger_ItemType__Buffer_CopyFrom(ItemType___int___int_int)_l 'BoSSS.Foundation.Comm.Many2ManyMessenger&lt;ItemType&gt;.Buffer.CopyFrom(ItemType[], int[], int, int).l') to i*[l](Many2ManyMessenger_ItemType__Buffer_CopyFrom_12wxMfRvnoMoZRsN0cHc4w.md#BoSSS_Foundation_Comm_Many2ManyMessenger_ItemType__Buffer_CopyFrom(ItemType___int___int_int)_l 'BoSSS.Foundation.Comm.Many2ManyMessenger&lt;ItemType&gt;.Buffer.CopyFrom(ItemType[], int[], int, int).l')+[l](Many2ManyMessenger_ItemType__Buffer_CopyFrom_12wxMfRvnoMoZRsN0cHc4w.md#BoSSS_Foundation_Comm_Many2ManyMessenger_ItemType__Buffer_CopyFrom(ItemType___int___int_int)_l 'BoSSS.Foundation.Comm.Many2ManyMessenger&lt;ItemType&gt;.Buffer.CopyFrom(ItemType[], int[], int, int).l')-1 of [array](Many2ManyMessenger_ItemType__Buffer_CopyFrom_12wxMfRvnoMoZRsN0cHc4w.md#BoSSS_Foundation_Comm_Many2ManyMessenger_ItemType__Buffer_CopyFrom(ItemType___int___int_int)_array 'BoSSS.Foundation.Comm.Many2ManyMessenger&lt;ItemType&gt;.Buffer.CopyFrom(ItemType[], int[], int, int).array')  
into the send buffer in subsequent order, starting at index [targetoffset](Many2ManyMessenger_ItemType__Buffer_CopyFrom_12wxMfRvnoMoZRsN0cHc4w.md#BoSSS_Foundation_Comm_Many2ManyMessenger_ItemType__Buffer_CopyFrom(ItemType___int___int_int)_targetoffset 'BoSSS.Foundation.Comm.Many2ManyMessenger&lt;ItemType&gt;.Buffer.CopyFrom(ItemType[], int[], int, int).targetoffset').  
```csharp
internal void CopyFrom(ItemType[] array, int[] arrayIndices, int l, int targetoffset);
```
#### Parameters
<a name='BoSSS_Foundation_Comm_Many2ManyMessenger_ItemType__Buffer_CopyFrom(ItemType___int___int_int)_array'></a>
`array` [ItemType](Many2ManyMessenger_ItemType__Buffer.md#BoSSS_Foundation_Comm_Many2ManyMessenger_ItemType__Buffer_ItemType 'BoSSS.Foundation.Comm.Many2ManyMessenger&lt;ItemType&gt;.Buffer.ItemType')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
  
<a name='BoSSS_Foundation_Comm_Many2ManyMessenger_ItemType__Buffer_CopyFrom(ItemType___int___int_int)_arrayIndices'></a>
`arrayIndices` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
indices of the entries in [array](Many2ManyMessenger_ItemType__Buffer_CopyFrom_12wxMfRvnoMoZRsN0cHc4w.md#BoSSS_Foundation_Comm_Many2ManyMessenger_ItemType__Buffer_CopyFrom(ItemType___int___int_int)_array 'BoSSS.Foundation.Comm.Many2ManyMessenger&lt;ItemType&gt;.Buffer.CopyFrom(ItemType[], int[], int, int).array') that should be copied
  
<a name='BoSSS_Foundation_Comm_Many2ManyMessenger_ItemType__Buffer_CopyFrom(ItemType___int___int_int)_l'></a>
`l` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
multiplyer for the indices in [arrayIndices](Many2ManyMessenger_ItemType__Buffer_CopyFrom_12wxMfRvnoMoZRsN0cHc4w.md#BoSSS_Foundation_Comm_Many2ManyMessenger_ItemType__Buffer_CopyFrom(ItemType___int___int_int)_arrayIndices 'BoSSS.Foundation.Comm.Many2ManyMessenger&lt;ItemType&gt;.Buffer.CopyFrom(ItemType[], int[], int, int).arrayIndices')
  
<a name='BoSSS_Foundation_Comm_Many2ManyMessenger_ItemType__Buffer_CopyFrom(ItemType___int___int_int)_targetoffset'></a>
`targetoffset` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
