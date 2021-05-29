#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Grid.RefElements](BoSSS_Foundation_Grid_RefElements.md 'BoSSS.Foundation.Grid.RefElements').[RefElement](RefElement.md 'BoSSS.Foundation.Grid.RefElements.RefElement')
## RefElement.GetForeignElementMapping(CellType, ExchangeFormats) Method
provides a permutation between BoSSS element numbering convention  
and other tools  
```csharp
public virtual int[] GetForeignElementMapping(BoSSS.Foundation.Grid.RefElements.CellType type, BoSSS.Foundation.Grid.RefElements.RefElement.ExchangeFormats conv);
```
#### Parameters
<a name='BoSSS_Foundation_Grid_RefElements_RefElement_GetForeignElementMapping(BoSSS_Foundation_Grid_RefElements_CellType_BoSSS_Foundation_Grid_RefElements_RefElement_ExchangeFormats)_type'></a>
`type` [CellType](CellType.md 'BoSSS.Foundation.Grid.RefElements.CellType')  
  
<a name='BoSSS_Foundation_Grid_RefElements_RefElement_GetForeignElementMapping(BoSSS_Foundation_Grid_RefElements_CellType_BoSSS_Foundation_Grid_RefElements_RefElement_ExchangeFormats)_conv'></a>
`conv` [ExchangeFormats](RefElement_ExchangeFormats.md 'BoSSS.Foundation.Grid.RefElements.RefElement.ExchangeFormats')  
  
#### Returns
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
the mapping from BoSSS to Foreign elements; <br />  
index <em>i</em>: BoSSS vertex index; <br />  
content <em>c</em>[<em>i</em>]: node index in the 'foreign'  
specification;<br />  
If the return value is null, the specific element, determined by  
the [type](RefElement_GetForeignElementMapping_6u1xFwQJzQiQ9rVmcrvSwQ.md#BoSSS_Foundation_Grid_RefElements_RefElement_GetForeignElementMapping(BoSSS_Foundation_Grid_RefElements_CellType_BoSSS_Foundation_Grid_RefElements_RefElement_ExchangeFormats)_type 'BoSSS.Foundation.Grid.RefElements.RefElement.GetForeignElementMapping(BoSSS.Foundation.Grid.RefElements.CellType, BoSSS.Foundation.Grid.RefElements.RefElement.ExchangeFormats).type'), is not supported in the foreign  
specification;  
