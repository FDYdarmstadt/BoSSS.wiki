#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation](BoSSS_Foundation.md 'BoSSS.Foundation').[INonlinearFlux](INonlinearFlux.md 'BoSSS.Foundation.INonlinearFlux')
## INonlinearFlux.InnerEdgeFlux(double, int, MultidimensionalArray, MultidimensionalArray, MultidimensionalArray[], MultidimensionalArray[], int, int, MultidimensionalArray) Method
```csharp
void InnerEdgeFlux(double time, int jEdge, ilPSP.MultidimensionalArray x, ilPSP.MultidimensionalArray normal, ilPSP.MultidimensionalArray[] Uin, ilPSP.MultidimensionalArray[] Uout, int Offset, int Lenght, ilPSP.MultidimensionalArray Output);
```
#### Parameters
<a name='BoSSS_Foundation_INonlinearFlux_InnerEdgeFlux(double_int_ilPSP_MultidimensionalArray_ilPSP_MultidimensionalArray_ilPSP_MultidimensionalArray___ilPSP_MultidimensionalArray___int_int_ilPSP_MultidimensionalArray)_time'></a>
`time` [System.Double](https://docs.microsoft.com/en-us/dotnet/api/System.Double 'System.Double')  
  
<a name='BoSSS_Foundation_INonlinearFlux_InnerEdgeFlux(double_int_ilPSP_MultidimensionalArray_ilPSP_MultidimensionalArray_ilPSP_MultidimensionalArray___ilPSP_MultidimensionalArray___int_int_ilPSP_MultidimensionalArray)_jEdge'></a>
`jEdge` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
index of first edge
  
<a name='BoSSS_Foundation_INonlinearFlux_InnerEdgeFlux(double_int_ilPSP_MultidimensionalArray_ilPSP_MultidimensionalArray_ilPSP_MultidimensionalArray___ilPSP_MultidimensionalArray___int_int_ilPSP_MultidimensionalArray)_x'></a>
`x` [ilPSP.MultidimensionalArray](https://docs.microsoft.com/en-us/dotnet/api/ilPSP.MultidimensionalArray 'ilPSP.MultidimensionalArray')  
  
<a name='BoSSS_Foundation_INonlinearFlux_InnerEdgeFlux(double_int_ilPSP_MultidimensionalArray_ilPSP_MultidimensionalArray_ilPSP_MultidimensionalArray___ilPSP_MultidimensionalArray___int_int_ilPSP_MultidimensionalArray)_normal'></a>
`normal` [ilPSP.MultidimensionalArray](https://docs.microsoft.com/en-us/dotnet/api/ilPSP.MultidimensionalArray 'ilPSP.MultidimensionalArray')  
edge normal's;  
1st index: local edge index, with some offset;  
2nd index: node index;  
3rd index: spatial dimension index  
  
<a name='BoSSS_Foundation_INonlinearFlux_InnerEdgeFlux(double_int_ilPSP_MultidimensionalArray_ilPSP_MultidimensionalArray_ilPSP_MultidimensionalArray___ilPSP_MultidimensionalArray___int_int_ilPSP_MultidimensionalArray)_Uin'></a>
`Uin` [ilPSP.MultidimensionalArray](https://docs.microsoft.com/en-us/dotnet/api/ilPSP.MultidimensionalArray 'ilPSP.MultidimensionalArray')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
  
<a name='BoSSS_Foundation_INonlinearFlux_InnerEdgeFlux(double_int_ilPSP_MultidimensionalArray_ilPSP_MultidimensionalArray_ilPSP_MultidimensionalArray___ilPSP_MultidimensionalArray___int_int_ilPSP_MultidimensionalArray)_Uout'></a>
`Uout` [ilPSP.MultidimensionalArray](https://docs.microsoft.com/en-us/dotnet/api/ilPSP.MultidimensionalArray 'ilPSP.MultidimensionalArray')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
  
<a name='BoSSS_Foundation_INonlinearFlux_InnerEdgeFlux(double_int_ilPSP_MultidimensionalArray_ilPSP_MultidimensionalArray_ilPSP_MultidimensionalArray___ilPSP_MultidimensionalArray___int_int_ilPSP_MultidimensionalArray)_Offset'></a>
`Offset` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
<a name='BoSSS_Foundation_INonlinearFlux_InnerEdgeFlux(double_int_ilPSP_MultidimensionalArray_ilPSP_MultidimensionalArray_ilPSP_MultidimensionalArray___ilPSP_MultidimensionalArray___int_int_ilPSP_MultidimensionalArray)_Lenght'></a>
`Lenght` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
<a name='BoSSS_Foundation_INonlinearFlux_InnerEdgeFlux(double_int_ilPSP_MultidimensionalArray_ilPSP_MultidimensionalArray_ilPSP_MultidimensionalArray___ilPSP_MultidimensionalArray___int_int_ilPSP_MultidimensionalArray)_Output'></a>
`Output` [ilPSP.MultidimensionalArray](https://docs.microsoft.com/en-us/dotnet/api/ilPSP.MultidimensionalArray 'ilPSP.MultidimensionalArray')  
  
