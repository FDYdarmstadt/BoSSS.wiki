#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Grid](BoSSS_Foundation_Grid.md 'BoSSS.Foundation.Grid')
## CellInfo Enum
Flags giving additional information on cells.  
```csharp
public enum CellInfo

```
#### Fields
<a name='BoSSS_Foundation_Grid_CellInfo_AllOn'></a>
`AllOn` -1  
All flags on, implementing this ensures that the enum   
is compiled using 32 bits.  
  
<a name='BoSSS_Foundation_Grid_CellInfo_CellIsAffineLinear'></a>
`CellIsAffineLinear` 8  
marks affine-linear cells  
  
<a name='BoSSS_Foundation_Grid_CellInfo_CellType_Mask'></a>
`CellType_Mask` 65280  
Marks the region of the info in which the cell type (see [CellType](CellType.md 'BoSSS.Foundation.Grid.RefElements.CellType'))  
is encoded.  
  
<a name='BoSSS_Foundation_Grid_CellInfo_IsAggregate'></a>
`IsAggregate` 16  
Marks cells which are aggregated from smaller parts.  
  
<a name='BoSSS_Foundation_Grid_CellInfo_RefElementIndex_Mask'></a>
`RefElementIndex_Mask` 7  
Marks the region of the info in which the reference element index index (index  
into [GridCommons.RefElements](https://docs.microsoft.com/en-us/dotnet/api/GridCommons.RefElements 'GridCommons.RefElements')) is encoded.  
  
<a name='BoSSS_Foundation_Grid_CellInfo_Undefined'></a>
`Undefined` 0  
initial value  
  
