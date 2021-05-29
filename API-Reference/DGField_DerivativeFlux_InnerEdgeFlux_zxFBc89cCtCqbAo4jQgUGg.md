#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation](BoSSS_Foundation.md 'BoSSS.Foundation').[DGField](DGField.md 'BoSSS.Foundation.DGField').[DerivativeFlux](DGField_DerivativeFlux.md 'BoSSS.Foundation.DGField.DerivativeFlux')
## DGField.DerivativeFlux.InnerEdgeFlux(double, int, MultidimensionalArray, MultidimensionalArray, MultidimensionalArray[], MultidimensionalArray[], int, int, MultidimensionalArray) Method
A central-difference flux for computing the  
[m_d](DGField_DerivativeFlux_m_d.md 'BoSSS.Foundation.DGField.DerivativeFlux.m_d')-th derivative;<br />  
see [InnerEdgeFlux(double, int, MultidimensionalArray, MultidimensionalArray, MultidimensionalArray[], MultidimensionalArray[], int, int, MultidimensionalArray)](INonlinearFlux_InnerEdgeFlux_1qFJDfqjtFS_IqqmfRkmDw.md 'BoSSS.Foundation.INonlinearFlux.InnerEdgeFlux(double, int, ilPSP.MultidimensionalArray, ilPSP.MultidimensionalArray, ilPSP.MultidimensionalArray[], ilPSP.MultidimensionalArray[], int, int, ilPSP.MultidimensionalArray)')
```csharp
public virtual void InnerEdgeFlux(double time, int jEdge, ilPSP.MultidimensionalArray X, ilPSP.MultidimensionalArray normal, ilPSP.MultidimensionalArray[] Uin, ilPSP.MultidimensionalArray[] Uot, int Offset, int Lenght, ilPSP.MultidimensionalArray Output);
```
#### Parameters
<a name='BoSSS_Foundation_DGField_DerivativeFlux_InnerEdgeFlux(double_int_ilPSP_MultidimensionalArray_ilPSP_MultidimensionalArray_ilPSP_MultidimensionalArray___ilPSP_MultidimensionalArray___int_int_ilPSP_MultidimensionalArray)_time'></a>
`time` [System.Double](https://docs.microsoft.com/en-us/dotnet/api/System.Double 'System.Double')  
  
<a name='BoSSS_Foundation_DGField_DerivativeFlux_InnerEdgeFlux(double_int_ilPSP_MultidimensionalArray_ilPSP_MultidimensionalArray_ilPSP_MultidimensionalArray___ilPSP_MultidimensionalArray___int_int_ilPSP_MultidimensionalArray)_jEdge'></a>
`jEdge` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
<a name='BoSSS_Foundation_DGField_DerivativeFlux_InnerEdgeFlux(double_int_ilPSP_MultidimensionalArray_ilPSP_MultidimensionalArray_ilPSP_MultidimensionalArray___ilPSP_MultidimensionalArray___int_int_ilPSP_MultidimensionalArray)_X'></a>
`X` [ilPSP.MultidimensionalArray](https://docs.microsoft.com/en-us/dotnet/api/ilPSP.MultidimensionalArray 'ilPSP.MultidimensionalArray')  
  
<a name='BoSSS_Foundation_DGField_DerivativeFlux_InnerEdgeFlux(double_int_ilPSP_MultidimensionalArray_ilPSP_MultidimensionalArray_ilPSP_MultidimensionalArray___ilPSP_MultidimensionalArray___int_int_ilPSP_MultidimensionalArray)_normal'></a>
`normal` [ilPSP.MultidimensionalArray](https://docs.microsoft.com/en-us/dotnet/api/ilPSP.MultidimensionalArray 'ilPSP.MultidimensionalArray')  
  
<a name='BoSSS_Foundation_DGField_DerivativeFlux_InnerEdgeFlux(double_int_ilPSP_MultidimensionalArray_ilPSP_MultidimensionalArray_ilPSP_MultidimensionalArray___ilPSP_MultidimensionalArray___int_int_ilPSP_MultidimensionalArray)_Uin'></a>
`Uin` [ilPSP.MultidimensionalArray](https://docs.microsoft.com/en-us/dotnet/api/ilPSP.MultidimensionalArray 'ilPSP.MultidimensionalArray')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
  
<a name='BoSSS_Foundation_DGField_DerivativeFlux_InnerEdgeFlux(double_int_ilPSP_MultidimensionalArray_ilPSP_MultidimensionalArray_ilPSP_MultidimensionalArray___ilPSP_MultidimensionalArray___int_int_ilPSP_MultidimensionalArray)_Uot'></a>
`Uot` [ilPSP.MultidimensionalArray](https://docs.microsoft.com/en-us/dotnet/api/ilPSP.MultidimensionalArray 'ilPSP.MultidimensionalArray')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
  
<a name='BoSSS_Foundation_DGField_DerivativeFlux_InnerEdgeFlux(double_int_ilPSP_MultidimensionalArray_ilPSP_MultidimensionalArray_ilPSP_MultidimensionalArray___ilPSP_MultidimensionalArray___int_int_ilPSP_MultidimensionalArray)_Offset'></a>
`Offset` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
<a name='BoSSS_Foundation_DGField_DerivativeFlux_InnerEdgeFlux(double_int_ilPSP_MultidimensionalArray_ilPSP_MultidimensionalArray_ilPSP_MultidimensionalArray___ilPSP_MultidimensionalArray___int_int_ilPSP_MultidimensionalArray)_Lenght'></a>
`Lenght` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
<a name='BoSSS_Foundation_DGField_DerivativeFlux_InnerEdgeFlux(double_int_ilPSP_MultidimensionalArray_ilPSP_MultidimensionalArray_ilPSP_MultidimensionalArray___ilPSP_MultidimensionalArray___int_int_ilPSP_MultidimensionalArray)_Output'></a>
`Output` [ilPSP.MultidimensionalArray](https://docs.microsoft.com/en-us/dotnet/api/ilPSP.MultidimensionalArray 'ilPSP.MultidimensionalArray')  
  

Implements [InnerEdgeFlux(double, int, MultidimensionalArray, MultidimensionalArray, MultidimensionalArray[], MultidimensionalArray[], int, int, MultidimensionalArray)](INonlinearFlux_InnerEdgeFlux_1qFJDfqjtFS_IqqmfRkmDw.md 'BoSSS.Foundation.INonlinearFlux.InnerEdgeFlux(double, int, ilPSP.MultidimensionalArray, ilPSP.MultidimensionalArray, ilPSP.MultidimensionalArray[], ilPSP.MultidimensionalArray[], int, int, ilPSP.MultidimensionalArray)')  
