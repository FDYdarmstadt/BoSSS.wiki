#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation](BoSSS_Foundation.md 'BoSSS.Foundation').[INonlinearFluxEx](INonlinearFluxEx.md 'BoSSS.Foundation.INonlinearFluxEx')
## INonlinearFluxEx.InnerEdgeFlux(double, int, MultidimensionalArray, MultidimensionalArray, MultidimensionalArray[], MultidimensionalArray[], MultidimensionalArray[], MultidimensionalArray[], int, int, MultidimensionalArray) Method
```csharp
void InnerEdgeFlux(double time, int jEdge, ilPSP.MultidimensionalArray x, ilPSP.MultidimensionalArray normal, ilPSP.MultidimensionalArray[] Uin, ilPSP.MultidimensionalArray[] Uout, ilPSP.MultidimensionalArray[] UinMean, ilPSP.MultidimensionalArray[] UoutMean, int Offset, int Lenght, ilPSP.MultidimensionalArray Output);
```
#### Parameters
<a name='BoSSS_Foundation_INonlinearFluxEx_InnerEdgeFlux(double_int_ilPSP_MultidimensionalArray_ilPSP_MultidimensionalArray_ilPSP_MultidimensionalArray___ilPSP_MultidimensionalArray___ilPSP_MultidimensionalArray___ilPSP_MultidimensionalArray___int_int_ilPSP_MultidimensionalArray)_time'></a>
`time` [System.Double](https://docs.microsoft.com/en-us/dotnet/api/System.Double 'System.Double')  
  
<a name='BoSSS_Foundation_INonlinearFluxEx_InnerEdgeFlux(double_int_ilPSP_MultidimensionalArray_ilPSP_MultidimensionalArray_ilPSP_MultidimensionalArray___ilPSP_MultidimensionalArray___ilPSP_MultidimensionalArray___ilPSP_MultidimensionalArray___int_int_ilPSP_MultidimensionalArray)_jEdge'></a>
`jEdge` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
local edge index of first edge to process  
  
<a name='BoSSS_Foundation_INonlinearFluxEx_InnerEdgeFlux(double_int_ilPSP_MultidimensionalArray_ilPSP_MultidimensionalArray_ilPSP_MultidimensionalArray___ilPSP_MultidimensionalArray___ilPSP_MultidimensionalArray___ilPSP_MultidimensionalArray___int_int_ilPSP_MultidimensionalArray)_x'></a>
`x` [ilPSP.MultidimensionalArray](https://docs.microsoft.com/en-us/dotnet/api/ilPSP.MultidimensionalArray 'ilPSP.MultidimensionalArray')  
  
<a name='BoSSS_Foundation_INonlinearFluxEx_InnerEdgeFlux(double_int_ilPSP_MultidimensionalArray_ilPSP_MultidimensionalArray_ilPSP_MultidimensionalArray___ilPSP_MultidimensionalArray___ilPSP_MultidimensionalArray___ilPSP_MultidimensionalArray___int_int_ilPSP_MultidimensionalArray)_normal'></a>
`normal` [ilPSP.MultidimensionalArray](https://docs.microsoft.com/en-us/dotnet/api/ilPSP.MultidimensionalArray 'ilPSP.MultidimensionalArray')  
  
<a name='BoSSS_Foundation_INonlinearFluxEx_InnerEdgeFlux(double_int_ilPSP_MultidimensionalArray_ilPSP_MultidimensionalArray_ilPSP_MultidimensionalArray___ilPSP_MultidimensionalArray___ilPSP_MultidimensionalArray___ilPSP_MultidimensionalArray___int_int_ilPSP_MultidimensionalArray)_Uin'></a>
`Uin` [ilPSP.MultidimensionalArray](https://docs.microsoft.com/en-us/dotnet/api/ilPSP.MultidimensionalArray 'ilPSP.MultidimensionalArray')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
  
<a name='BoSSS_Foundation_INonlinearFluxEx_InnerEdgeFlux(double_int_ilPSP_MultidimensionalArray_ilPSP_MultidimensionalArray_ilPSP_MultidimensionalArray___ilPSP_MultidimensionalArray___ilPSP_MultidimensionalArray___ilPSP_MultidimensionalArray___int_int_ilPSP_MultidimensionalArray)_Uout'></a>
`Uout` [ilPSP.MultidimensionalArray](https://docs.microsoft.com/en-us/dotnet/api/ilPSP.MultidimensionalArray 'ilPSP.MultidimensionalArray')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
  
<a name='BoSSS_Foundation_INonlinearFluxEx_InnerEdgeFlux(double_int_ilPSP_MultidimensionalArray_ilPSP_MultidimensionalArray_ilPSP_MultidimensionalArray___ilPSP_MultidimensionalArray___ilPSP_MultidimensionalArray___ilPSP_MultidimensionalArray___int_int_ilPSP_MultidimensionalArray)_UinMean'></a>
`UinMean` [ilPSP.MultidimensionalArray](https://docs.microsoft.com/en-us/dotnet/api/ilPSP.MultidimensionalArray 'ilPSP.MultidimensionalArray')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
  
<a name='BoSSS_Foundation_INonlinearFluxEx_InnerEdgeFlux(double_int_ilPSP_MultidimensionalArray_ilPSP_MultidimensionalArray_ilPSP_MultidimensionalArray___ilPSP_MultidimensionalArray___ilPSP_MultidimensionalArray___ilPSP_MultidimensionalArray___int_int_ilPSP_MultidimensionalArray)_UoutMean'></a>
`UoutMean` [ilPSP.MultidimensionalArray](https://docs.microsoft.com/en-us/dotnet/api/ilPSP.MultidimensionalArray 'ilPSP.MultidimensionalArray')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
  
<a name='BoSSS_Foundation_INonlinearFluxEx_InnerEdgeFlux(double_int_ilPSP_MultidimensionalArray_ilPSP_MultidimensionalArray_ilPSP_MultidimensionalArray___ilPSP_MultidimensionalArray___ilPSP_MultidimensionalArray___ilPSP_MultidimensionalArray___int_int_ilPSP_MultidimensionalArray)_Offset'></a>
`Offset` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
<a name='BoSSS_Foundation_INonlinearFluxEx_InnerEdgeFlux(double_int_ilPSP_MultidimensionalArray_ilPSP_MultidimensionalArray_ilPSP_MultidimensionalArray___ilPSP_MultidimensionalArray___ilPSP_MultidimensionalArray___ilPSP_MultidimensionalArray___int_int_ilPSP_MultidimensionalArray)_Lenght'></a>
`Lenght` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
<a name='BoSSS_Foundation_INonlinearFluxEx_InnerEdgeFlux(double_int_ilPSP_MultidimensionalArray_ilPSP_MultidimensionalArray_ilPSP_MultidimensionalArray___ilPSP_MultidimensionalArray___ilPSP_MultidimensionalArray___ilPSP_MultidimensionalArray___int_int_ilPSP_MultidimensionalArray)_Output'></a>
`Output` [ilPSP.MultidimensionalArray](https://docs.microsoft.com/en-us/dotnet/api/ilPSP.MultidimensionalArray 'ilPSP.MultidimensionalArray')  
  
