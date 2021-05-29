#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation](BoSSS_Foundation.md 'BoSSS.Foundation').[INonlinearFlux](INonlinearFlux.md 'BoSSS.Foundation.INonlinearFlux')
## INonlinearFlux.Flux(double, MultidimensionalArray, MultidimensionalArray[], int, int, MultidimensionalArray) Method
```csharp
void Flux(double time, ilPSP.MultidimensionalArray x, ilPSP.MultidimensionalArray[] U, int Offset, int Length, ilPSP.MultidimensionalArray Output);
```
#### Parameters
<a name='BoSSS_Foundation_INonlinearFlux_Flux(double_ilPSP_MultidimensionalArray_ilPSP_MultidimensionalArray___int_int_ilPSP_MultidimensionalArray)_time'></a>
`time` [System.Double](https://docs.microsoft.com/en-us/dotnet/api/System.Double 'System.Double')  
  
<a name='BoSSS_Foundation_INonlinearFlux_Flux(double_ilPSP_MultidimensionalArray_ilPSP_MultidimensionalArray___int_int_ilPSP_MultidimensionalArray)_x'></a>
`x` [ilPSP.MultidimensionalArray](https://docs.microsoft.com/en-us/dotnet/api/ilPSP.MultidimensionalArray 'ilPSP.MultidimensionalArray')  
nodes position in global space;  
1st index: cell index with some offset;  
2nd index: node index within cell;  
3rd index: spatial dimension;  
  
<a name='BoSSS_Foundation_INonlinearFlux_Flux(double_ilPSP_MultidimensionalArray_ilPSP_MultidimensionalArray___int_int_ilPSP_MultidimensionalArray)_U'></a>
`U` [ilPSP.MultidimensionalArray](https://docs.microsoft.com/en-us/dotnet/api/ilPSP.MultidimensionalArray 'ilPSP.MultidimensionalArray')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
1st index: Field index as defined by   
2nd index: cell index with some offset;  
3rd index: node index within cell;  
  
<a name='BoSSS_Foundation_INonlinearFlux_Flux(double_ilPSP_MultidimensionalArray_ilPSP_MultidimensionalArray___int_int_ilPSP_MultidimensionalArray)_Offset'></a>
`Offset` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
1st cell index into [x](INonlinearFlux_Flux_PD5mwsu9tuAeu7W8kntmvQ.md#BoSSS_Foundation_INonlinearFlux_Flux(double_ilPSP_MultidimensionalArray_ilPSP_MultidimensionalArray___int_int_ilPSP_MultidimensionalArray)_x 'BoSSS.Foundation.INonlinearFlux.Flux(double, ilPSP.MultidimensionalArray, ilPSP.MultidimensionalArray[], int, int, ilPSP.MultidimensionalArray).x') that must be evaluated.  
Evaluation has to be done only for the cells from index [Offset](INonlinearFlux_Flux_PD5mwsu9tuAeu7W8kntmvQ.md#BoSSS_Foundation_INonlinearFlux_Flux(double_ilPSP_MultidimensionalArray_ilPSP_MultidimensionalArray___int_int_ilPSP_MultidimensionalArray)_Offset 'BoSSS.Foundation.INonlinearFlux.Flux(double, ilPSP.MultidimensionalArray, ilPSP.MultidimensionalArray[], int, int, ilPSP.MultidimensionalArray).Offset') to   
[Offset](INonlinearFlux_Flux_PD5mwsu9tuAeu7W8kntmvQ.md#BoSSS_Foundation_INonlinearFlux_Flux(double_ilPSP_MultidimensionalArray_ilPSP_MultidimensionalArray___int_int_ilPSP_MultidimensionalArray)_Offset 'BoSSS.Foundation.INonlinearFlux.Flux(double, ilPSP.MultidimensionalArray, ilPSP.MultidimensionalArray[], int, int, ilPSP.MultidimensionalArray).Offset')+[Length](INonlinearFlux_Flux_PD5mwsu9tuAeu7W8kntmvQ.md#BoSSS_Foundation_INonlinearFlux_Flux(double_ilPSP_MultidimensionalArray_ilPSP_MultidimensionalArray___int_int_ilPSP_MultidimensionalArray)_Length 'BoSSS.Foundation.INonlinearFlux.Flux(double, ilPSP.MultidimensionalArray, ilPSP.MultidimensionalArray[], int, int, ilPSP.MultidimensionalArray).Length')-1;  
  
<a name='BoSSS_Foundation_INonlinearFlux_Flux(double_ilPSP_MultidimensionalArray_ilPSP_MultidimensionalArray___int_int_ilPSP_MultidimensionalArray)_Length'></a>
`Length` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
Number of cells to evaluate; NOT EQUAL to the 1st length of [x](INonlinearFlux_Flux_PD5mwsu9tuAeu7W8kntmvQ.md#BoSSS_Foundation_INonlinearFlux_Flux(double_ilPSP_MultidimensionalArray_ilPSP_MultidimensionalArray___int_int_ilPSP_MultidimensionalArray)_x 'BoSSS.Foundation.INonlinearFlux.Flux(double, ilPSP.MultidimensionalArray, ilPSP.MultidimensionalArray[], int, int, ilPSP.MultidimensionalArray).x') or [Output](INonlinearFlux_Flux_PD5mwsu9tuAeu7W8kntmvQ.md#BoSSS_Foundation_INonlinearFlux_Flux(double_ilPSP_MultidimensionalArray_ilPSP_MultidimensionalArray___int_int_ilPSP_MultidimensionalArray)_Output 'BoSSS.Foundation.INonlinearFlux.Flux(double, ilPSP.MultidimensionalArray, ilPSP.MultidimensionalArray[], int, int, ilPSP.MultidimensionalArray).Output')!!!  
  
<a name='BoSSS_Foundation_INonlinearFlux_Flux(double_ilPSP_MultidimensionalArray_ilPSP_MultidimensionalArray___int_int_ilPSP_MultidimensionalArray)_Output'></a>
`Output` [ilPSP.MultidimensionalArray](https://docs.microsoft.com/en-us/dotnet/api/ilPSP.MultidimensionalArray 'ilPSP.MultidimensionalArray')  
On exit, the flux vector field value for the corresponding nodes in [x](INonlinearFlux_Flux_PD5mwsu9tuAeu7W8kntmvQ.md#BoSSS_Foundation_INonlinearFlux_Flux(double_ilPSP_MultidimensionalArray_ilPSP_MultidimensionalArray___int_int_ilPSP_MultidimensionalArray)_x 'BoSSS.Foundation.INonlinearFlux.Flux(double, ilPSP.MultidimensionalArray, ilPSP.MultidimensionalArray[], int, int, ilPSP.MultidimensionalArray).x') should be   
<em>accumulated</em> here;<br />  
1st index: cell index with some offset;  
2nd index: node index;  
3rd index: spatial dimension;  
All indices correspond with [x](INonlinearFlux_Flux_PD5mwsu9tuAeu7W8kntmvQ.md#BoSSS_Foundation_INonlinearFlux_Flux(double_ilPSP_MultidimensionalArray_ilPSP_MultidimensionalArray___int_int_ilPSP_MultidimensionalArray)_x 'BoSSS.Foundation.INonlinearFlux.Flux(double, ilPSP.MultidimensionalArray, ilPSP.MultidimensionalArray[], int, int, ilPSP.MultidimensionalArray).x');  
  
