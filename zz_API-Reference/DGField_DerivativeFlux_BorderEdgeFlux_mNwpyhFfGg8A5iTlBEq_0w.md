#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation](BoSSS_Foundation.md 'BoSSS.Foundation').[DGField](DGField.md 'BoSSS.Foundation.DGField').[DerivativeFlux](DGField_DerivativeFlux.md 'BoSSS.Foundation.DGField.DerivativeFlux')
## DGField.DerivativeFlux.BorderEdgeFlux(double, int, MultidimensionalArray, MultidimensionalArray, bool, byte[], int, MultidimensionalArray[], int, int, MultidimensionalArray) Method
see [BorderEdgeFlux(double, int, MultidimensionalArray, MultidimensionalArray, bool, byte[], int, MultidimensionalArray[], int, int, MultidimensionalArray)](INonlinearFlux_BorderEdgeFlux_Pv9VKciNMmV_NWfaZpzZFw.md 'BoSSS.Foundation.INonlinearFlux.BorderEdgeFlux(double, int, ilPSP.MultidimensionalArray, ilPSP.MultidimensionalArray, bool, byte[], int, ilPSP.MultidimensionalArray[], int, int, ilPSP.MultidimensionalArray)')
```csharp
public virtual void BorderEdgeFlux(double time, int jEdge, ilPSP.MultidimensionalArray X, ilPSP.MultidimensionalArray normal, bool flipNormal, byte[] EdgeTags, int EdgeTagsOffset, ilPSP.MultidimensionalArray[] Uin, int Offset, int Lenght, ilPSP.MultidimensionalArray Output);
```
#### Parameters
<a name='BoSSS_Foundation_DGField_DerivativeFlux_BorderEdgeFlux(double_int_ilPSP_MultidimensionalArray_ilPSP_MultidimensionalArray_bool_byte___int_ilPSP_MultidimensionalArray___int_int_ilPSP_MultidimensionalArray)_time'></a>
`time` [System.Double](https://docs.microsoft.com/en-us/dotnet/api/System.Double 'System.Double')  
  
<a name='BoSSS_Foundation_DGField_DerivativeFlux_BorderEdgeFlux(double_int_ilPSP_MultidimensionalArray_ilPSP_MultidimensionalArray_bool_byte___int_ilPSP_MultidimensionalArray___int_int_ilPSP_MultidimensionalArray)_jEdge'></a>
`jEdge` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
<a name='BoSSS_Foundation_DGField_DerivativeFlux_BorderEdgeFlux(double_int_ilPSP_MultidimensionalArray_ilPSP_MultidimensionalArray_bool_byte___int_ilPSP_MultidimensionalArray___int_int_ilPSP_MultidimensionalArray)_X'></a>
`X` [ilPSP.MultidimensionalArray](https://docs.microsoft.com/en-us/dotnet/api/ilPSP.MultidimensionalArray 'ilPSP.MultidimensionalArray')  
  
<a name='BoSSS_Foundation_DGField_DerivativeFlux_BorderEdgeFlux(double_int_ilPSP_MultidimensionalArray_ilPSP_MultidimensionalArray_bool_byte___int_ilPSP_MultidimensionalArray___int_int_ilPSP_MultidimensionalArray)_normal'></a>
`normal` [ilPSP.MultidimensionalArray](https://docs.microsoft.com/en-us/dotnet/api/ilPSP.MultidimensionalArray 'ilPSP.MultidimensionalArray')  
  
<a name='BoSSS_Foundation_DGField_DerivativeFlux_BorderEdgeFlux(double_int_ilPSP_MultidimensionalArray_ilPSP_MultidimensionalArray_bool_byte___int_ilPSP_MultidimensionalArray___int_int_ilPSP_MultidimensionalArray)_flipNormal'></a>
`flipNormal` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
  
<a name='BoSSS_Foundation_DGField_DerivativeFlux_BorderEdgeFlux(double_int_ilPSP_MultidimensionalArray_ilPSP_MultidimensionalArray_bool_byte___int_ilPSP_MultidimensionalArray___int_int_ilPSP_MultidimensionalArray)_EdgeTags'></a>
`EdgeTags` [System.Byte](https://docs.microsoft.com/en-us/dotnet/api/System.Byte 'System.Byte')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
  
<a name='BoSSS_Foundation_DGField_DerivativeFlux_BorderEdgeFlux(double_int_ilPSP_MultidimensionalArray_ilPSP_MultidimensionalArray_bool_byte___int_ilPSP_MultidimensionalArray___int_int_ilPSP_MultidimensionalArray)_EdgeTagsOffset'></a>
`EdgeTagsOffset` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
<a name='BoSSS_Foundation_DGField_DerivativeFlux_BorderEdgeFlux(double_int_ilPSP_MultidimensionalArray_ilPSP_MultidimensionalArray_bool_byte___int_ilPSP_MultidimensionalArray___int_int_ilPSP_MultidimensionalArray)_Uin'></a>
`Uin` [ilPSP.MultidimensionalArray](https://docs.microsoft.com/en-us/dotnet/api/ilPSP.MultidimensionalArray 'ilPSP.MultidimensionalArray')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
  
<a name='BoSSS_Foundation_DGField_DerivativeFlux_BorderEdgeFlux(double_int_ilPSP_MultidimensionalArray_ilPSP_MultidimensionalArray_bool_byte___int_ilPSP_MultidimensionalArray___int_int_ilPSP_MultidimensionalArray)_Offset'></a>
`Offset` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
<a name='BoSSS_Foundation_DGField_DerivativeFlux_BorderEdgeFlux(double_int_ilPSP_MultidimensionalArray_ilPSP_MultidimensionalArray_bool_byte___int_ilPSP_MultidimensionalArray___int_int_ilPSP_MultidimensionalArray)_Lenght'></a>
`Lenght` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
<a name='BoSSS_Foundation_DGField_DerivativeFlux_BorderEdgeFlux(double_int_ilPSP_MultidimensionalArray_ilPSP_MultidimensionalArray_bool_byte___int_ilPSP_MultidimensionalArray___int_int_ilPSP_MultidimensionalArray)_Output'></a>
`Output` [ilPSP.MultidimensionalArray](https://docs.microsoft.com/en-us/dotnet/api/ilPSP.MultidimensionalArray 'ilPSP.MultidimensionalArray')  
  

Implements [BorderEdgeFlux(double, int, MultidimensionalArray, MultidimensionalArray, bool, byte[], int, MultidimensionalArray[], int, int, MultidimensionalArray)](INonlinearFlux_BorderEdgeFlux_Pv9VKciNMmV_NWfaZpzZFw.md 'BoSSS.Foundation.INonlinearFlux.BorderEdgeFlux(double, int, ilPSP.MultidimensionalArray, ilPSP.MultidimensionalArray, bool, byte[], int, ilPSP.MultidimensionalArray[], int, int, ilPSP.MultidimensionalArray)')  
