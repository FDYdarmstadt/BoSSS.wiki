#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation](BoSSS_Foundation.md 'BoSSS.Foundation').[INonlinearFluxEx](INonlinearFluxEx.md 'BoSSS.Foundation.INonlinearFluxEx')
## INonlinearFluxEx.BorderEdgeFlux(double, int, MultidimensionalArray, MultidimensionalArray, bool, byte[], int, MultidimensionalArray[], MultidimensionalArray[], int, int, MultidimensionalArray) Method
Numerical flux at edges on the boundary of the physical domain  
```csharp
void BorderEdgeFlux(double time, int jEdge, ilPSP.MultidimensionalArray x, ilPSP.MultidimensionalArray normal, bool normalFliped, byte[] EdgeTags, int EdgeTagsOffset, ilPSP.MultidimensionalArray[] Uin, ilPSP.MultidimensionalArray[] UinMean, int IndexOffset, int Lenght, ilPSP.MultidimensionalArray Output);
```
#### Parameters
<a name='BoSSS_Foundation_INonlinearFluxEx_BorderEdgeFlux(double_int_ilPSP_MultidimensionalArray_ilPSP_MultidimensionalArray_bool_byte___int_ilPSP_MultidimensionalArray___ilPSP_MultidimensionalArray___int_int_ilPSP_MultidimensionalArray)_time'></a>
`time` [System.Double](https://docs.microsoft.com/en-us/dotnet/api/System.Double 'System.Double')  
actual time
  
<a name='BoSSS_Foundation_INonlinearFluxEx_BorderEdgeFlux(double_int_ilPSP_MultidimensionalArray_ilPSP_MultidimensionalArray_bool_byte___int_ilPSP_MultidimensionalArray___ilPSP_MultidimensionalArray___int_int_ilPSP_MultidimensionalArray)_jEdge'></a>
`jEdge` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
local edge index of first edge to process  
  
<a name='BoSSS_Foundation_INonlinearFluxEx_BorderEdgeFlux(double_int_ilPSP_MultidimensionalArray_ilPSP_MultidimensionalArray_bool_byte___int_ilPSP_MultidimensionalArray___ilPSP_MultidimensionalArray___int_int_ilPSP_MultidimensionalArray)_x'></a>
`x` [ilPSP.MultidimensionalArray](https://docs.microsoft.com/en-us/dotnet/api/ilPSP.MultidimensionalArray 'ilPSP.MultidimensionalArray')  
1st index: local edge index, with some offset;  
2nd index: node index;  
3rd index: spatial dimension index  
  
<a name='BoSSS_Foundation_INonlinearFluxEx_BorderEdgeFlux(double_int_ilPSP_MultidimensionalArray_ilPSP_MultidimensionalArray_bool_byte___int_ilPSP_MultidimensionalArray___ilPSP_MultidimensionalArray___int_int_ilPSP_MultidimensionalArray)_normal'></a>
`normal` [ilPSP.MultidimensionalArray](https://docs.microsoft.com/en-us/dotnet/api/ilPSP.MultidimensionalArray 'ilPSP.MultidimensionalArray')  
1st index: local edge index, with some offset;  
2nd index: node index;  
3rd index: spatial dimension index  
  
<a name='BoSSS_Foundation_INonlinearFluxEx_BorderEdgeFlux(double_int_ilPSP_MultidimensionalArray_ilPSP_MultidimensionalArray_bool_byte___int_ilPSP_MultidimensionalArray___ilPSP_MultidimensionalArray___int_int_ilPSP_MultidimensionalArray)_normalFliped'></a>
`normalFliped` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
  
<a name='BoSSS_Foundation_INonlinearFluxEx_BorderEdgeFlux(double_int_ilPSP_MultidimensionalArray_ilPSP_MultidimensionalArray_bool_byte___int_ilPSP_MultidimensionalArray___ilPSP_MultidimensionalArray___int_int_ilPSP_MultidimensionalArray)_EdgeTags'></a>
`EdgeTags` [System.Byte](https://docs.microsoft.com/en-us/dotnet/api/System.Byte 'System.Byte')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
  
<a name='BoSSS_Foundation_INonlinearFluxEx_BorderEdgeFlux(double_int_ilPSP_MultidimensionalArray_ilPSP_MultidimensionalArray_bool_byte___int_ilPSP_MultidimensionalArray___ilPSP_MultidimensionalArray___int_int_ilPSP_MultidimensionalArray)_EdgeTagsOffset'></a>
`EdgeTagsOffset` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
<a name='BoSSS_Foundation_INonlinearFluxEx_BorderEdgeFlux(double_int_ilPSP_MultidimensionalArray_ilPSP_MultidimensionalArray_bool_byte___int_ilPSP_MultidimensionalArray___ilPSP_MultidimensionalArray___int_int_ilPSP_MultidimensionalArray)_Uin'></a>
`Uin` [ilPSP.MultidimensionalArray](https://docs.microsoft.com/en-us/dotnet/api/ilPSP.MultidimensionalArray 'ilPSP.MultidimensionalArray')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
1st index: edge index, with some offset;  
2nd index: node index;  
  
<a name='BoSSS_Foundation_INonlinearFluxEx_BorderEdgeFlux(double_int_ilPSP_MultidimensionalArray_ilPSP_MultidimensionalArray_bool_byte___int_ilPSP_MultidimensionalArray___ilPSP_MultidimensionalArray___int_int_ilPSP_MultidimensionalArray)_UinMean'></a>
`UinMean` [ilPSP.MultidimensionalArray](https://docs.microsoft.com/en-us/dotnet/api/ilPSP.MultidimensionalArray 'ilPSP.MultidimensionalArray')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
  
<a name='BoSSS_Foundation_INonlinearFluxEx_BorderEdgeFlux(double_int_ilPSP_MultidimensionalArray_ilPSP_MultidimensionalArray_bool_byte___int_ilPSP_MultidimensionalArray___ilPSP_MultidimensionalArray___int_int_ilPSP_MultidimensionalArray)_IndexOffset'></a>
`IndexOffset` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
an index offset into the first dimension of   
[Output](INonlinearFluxEx_BorderEdgeFlux_aTly7oZZMVTrZRdROTGrxg.md#BoSSS_Foundation_INonlinearFluxEx_BorderEdgeFlux(double_int_ilPSP_MultidimensionalArray_ilPSP_MultidimensionalArray_bool_byte___int_ilPSP_MultidimensionalArray___ilPSP_MultidimensionalArray___int_int_ilPSP_MultidimensionalArray)_Output 'BoSSS.Foundation.INonlinearFluxEx.BorderEdgeFlux(double, int, ilPSP.MultidimensionalArray, ilPSP.MultidimensionalArray, bool, byte[], int, ilPSP.MultidimensionalArray[], ilPSP.MultidimensionalArray[], int, int, ilPSP.MultidimensionalArray).Output'), [x](INonlinearFluxEx_BorderEdgeFlux_aTly7oZZMVTrZRdROTGrxg.md#BoSSS_Foundation_INonlinearFluxEx_BorderEdgeFlux(double_int_ilPSP_MultidimensionalArray_ilPSP_MultidimensionalArray_bool_byte___int_ilPSP_MultidimensionalArray___ilPSP_MultidimensionalArray___int_int_ilPSP_MultidimensionalArray)_x 'BoSSS.Foundation.INonlinearFluxEx.BorderEdgeFlux(double, int, ilPSP.MultidimensionalArray, ilPSP.MultidimensionalArray, bool, byte[], int, ilPSP.MultidimensionalArray[], ilPSP.MultidimensionalArray[], int, int, ilPSP.MultidimensionalArray).x') and each [Uin](INonlinearFluxEx_BorderEdgeFlux_aTly7oZZMVTrZRdROTGrxg.md#BoSSS_Foundation_INonlinearFluxEx_BorderEdgeFlux(double_int_ilPSP_MultidimensionalArray_ilPSP_MultidimensionalArray_bool_byte___int_ilPSP_MultidimensionalArray___ilPSP_MultidimensionalArray___int_int_ilPSP_MultidimensionalArray)_Uin 'BoSSS.Foundation.INonlinearFluxEx.BorderEdgeFlux(double, int, ilPSP.MultidimensionalArray, ilPSP.MultidimensionalArray, bool, byte[], int, ilPSP.MultidimensionalArray[], ilPSP.MultidimensionalArray[], int, int, ilPSP.MultidimensionalArray).Uin')-entry;  
  
<a name='BoSSS_Foundation_INonlinearFluxEx_BorderEdgeFlux(double_int_ilPSP_MultidimensionalArray_ilPSP_MultidimensionalArray_bool_byte___int_ilPSP_MultidimensionalArray___ilPSP_MultidimensionalArray___int_int_ilPSP_MultidimensionalArray)_Lenght'></a>
`Lenght` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
number of edges to process  
  
<a name='BoSSS_Foundation_INonlinearFluxEx_BorderEdgeFlux(double_int_ilPSP_MultidimensionalArray_ilPSP_MultidimensionalArray_bool_byte___int_ilPSP_MultidimensionalArray___ilPSP_MultidimensionalArray___int_int_ilPSP_MultidimensionalArray)_Output'></a>
`Output` [ilPSP.MultidimensionalArray](https://docs.microsoft.com/en-us/dotnet/api/ilPSP.MultidimensionalArray 'ilPSP.MultidimensionalArray')  
accumulator (!) for output values;  
1st index: local edge index, with some offset;  
2nd index: node index;  
  
