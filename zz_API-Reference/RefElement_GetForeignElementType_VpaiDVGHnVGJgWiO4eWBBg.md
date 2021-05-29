#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Grid.RefElements](BoSSS_Foundation_Grid_RefElements.md 'BoSSS.Foundation.Grid.RefElements').[RefElement](RefElement.md 'BoSSS.Foundation.Grid.RefElements.RefElement')
## RefElement.GetForeignElementType(CellType, ExchangeFormats, string, int) Method
converts a BoSSS Element specification (given by the object type of  
this object [System.Object.GetType](https://docs.microsoft.com/en-us/dotnet/api/System.Object.GetType 'System.Object.GetType'), the minor type index  
[type](RefElement_GetForeignElementType_VpaiDVGHnVGJgWiO4eWBBg.md#BoSSS_Foundation_Grid_RefElements_RefElement_GetForeignElementType(BoSSS_Foundation_Grid_RefElements_CellType_BoSSS_Foundation_Grid_RefElements_RefElement_ExchangeFormats_string_int)_type 'BoSSS.Foundation.Grid.RefElements.RefElement.GetForeignElementType(BoSSS.Foundation.Grid.RefElements.CellType, BoSSS.Foundation.Grid.RefElements.RefElement.ExchangeFormats, string, int).type')) into a foreign specification.  
```csharp
public abstract void GetForeignElementType(BoSSS.Foundation.Grid.RefElements.CellType type, BoSSS.Foundation.Grid.RefElements.RefElement.ExchangeFormats conv, out string ForeignName, out int ForeignTypeConstant);
```
#### Parameters
<a name='BoSSS_Foundation_Grid_RefElements_RefElement_GetForeignElementType(BoSSS_Foundation_Grid_RefElements_CellType_BoSSS_Foundation_Grid_RefElements_RefElement_ExchangeFormats_string_int)_type'></a>
`type` [CellType](CellType.md 'BoSSS.Foundation.Grid.RefElements.CellType')  
BoSSS cell type specification
  
<a name='BoSSS_Foundation_Grid_RefElements_RefElement_GetForeignElementType(BoSSS_Foundation_Grid_RefElements_CellType_BoSSS_Foundation_Grid_RefElements_RefElement_ExchangeFormats_string_int)_conv'></a>
`conv` [ExchangeFormats](RefElement_ExchangeFormats.md 'BoSSS.Foundation.Grid.RefElements.RefElement.ExchangeFormats')  
Foreign format convention
  
<a name='BoSSS_Foundation_Grid_RefElements_RefElement_GetForeignElementType(BoSSS_Foundation_Grid_RefElements_CellType_BoSSS_Foundation_Grid_RefElements_RefElement_ExchangeFormats_string_int)_ForeignName'></a>
`ForeignName` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
If specified in the [conv](RefElement_GetForeignElementType_VpaiDVGHnVGJgWiO4eWBBg.md#BoSSS_Foundation_Grid_RefElements_RefElement_GetForeignElementType(BoSSS_Foundation_Grid_RefElements_CellType_BoSSS_Foundation_Grid_RefElements_RefElement_ExchangeFormats_string_int)_conv 'BoSSS.Foundation.Grid.RefElements.RefElement.GetForeignElementType(BoSSS.Foundation.Grid.RefElements.CellType, BoSSS.Foundation.Grid.RefElements.RefElement.ExchangeFormats, string, int).conv')-convention, the element  
name.  
  
<a name='BoSSS_Foundation_Grid_RefElements_RefElement_GetForeignElementType(BoSSS_Foundation_Grid_RefElements_CellType_BoSSS_Foundation_Grid_RefElements_RefElement_ExchangeFormats_string_int)_ForeignTypeConstant'></a>
`ForeignTypeConstant` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
If specified in the [conv](RefElement_GetForeignElementType_VpaiDVGHnVGJgWiO4eWBBg.md#BoSSS_Foundation_Grid_RefElements_RefElement_GetForeignElementType(BoSSS_Foundation_Grid_RefElements_CellType_BoSSS_Foundation_Grid_RefElements_RefElement_ExchangeFormats_string_int)_conv 'BoSSS.Foundation.Grid.RefElements.RefElement.GetForeignElementType(BoSSS.Foundation.Grid.RefElements.CellType, BoSSS.Foundation.Grid.RefElements.RefElement.ExchangeFormats, string, int).conv')-convention, some integer  
constant which identifies the element type..  
  
