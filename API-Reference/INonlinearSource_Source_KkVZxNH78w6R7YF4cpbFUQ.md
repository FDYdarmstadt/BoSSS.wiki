#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation](BoSSS_Foundation.md 'BoSSS.Foundation').[INonlinearSource](INonlinearSource.md 'BoSSS.Foundation.INonlinearSource')
## INonlinearSource.Source(double, MultidimensionalArray, MultidimensionalArray[], int, int, int, MultidimensionalArray) Method
the point-wise source term <em>f</em>;  
```csharp
void Source(double time, ilPSP.MultidimensionalArray x, ilPSP.MultidimensionalArray[] U, int IndexOffset, int FirstCellInd, int Lenght, ilPSP.MultidimensionalArray Output);
```
#### Parameters
<a name='BoSSS_Foundation_INonlinearSource_Source(double_ilPSP_MultidimensionalArray_ilPSP_MultidimensionalArray___int_int_int_ilPSP_MultidimensionalArray)_time'></a>
`time` [System.Double](https://docs.microsoft.com/en-us/dotnet/api/System.Double 'System.Double')  
  
<a name='BoSSS_Foundation_INonlinearSource_Source(double_ilPSP_MultidimensionalArray_ilPSP_MultidimensionalArray___int_int_int_ilPSP_MultidimensionalArray)_x'></a>
`x` [ilPSP.MultidimensionalArray](https://docs.microsoft.com/en-us/dotnet/api/ilPSP.MultidimensionalArray 'ilPSP.MultidimensionalArray')  
global coordinated of quadrature nodes for each cell  
1st index: cell index  
2nd index: quadrature node index  
3rd index: spatial dimension  
  
<a name='BoSSS_Foundation_INonlinearSource_Source(double_ilPSP_MultidimensionalArray_ilPSP_MultidimensionalArray___int_int_int_ilPSP_MultidimensionalArray)_U'></a>
`U` [ilPSP.MultidimensionalArray](https://docs.microsoft.com/en-us/dotnet/api/ilPSP.MultidimensionalArray 'ilPSP.MultidimensionalArray')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
  
<a name='BoSSS_Foundation_INonlinearSource_Source(double_ilPSP_MultidimensionalArray_ilPSP_MultidimensionalArray___int_int_int_ilPSP_MultidimensionalArray)_IndexOffset'></a>
`IndexOffset` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
<a name='BoSSS_Foundation_INonlinearSource_Source(double_ilPSP_MultidimensionalArray_ilPSP_MultidimensionalArray___int_int_int_ilPSP_MultidimensionalArray)_FirstCellInd'></a>
`FirstCellInd` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
index of the first of the [Lenght](INonlinearSource_Source_KkVZxNH78w6R7YF4cpbFUQ.md#BoSSS_Foundation_INonlinearSource_Source(double_ilPSP_MultidimensionalArray_ilPSP_MultidimensionalArray___int_int_int_ilPSP_MultidimensionalArray)_Lenght 'BoSSS.Foundation.INonlinearSource.Source(double, ilPSP.MultidimensionalArray, ilPSP.MultidimensionalArray[], int, int, int, ilPSP.MultidimensionalArray).Lenght') cells to process  
  
<a name='BoSSS_Foundation_INonlinearSource_Source(double_ilPSP_MultidimensionalArray_ilPSP_MultidimensionalArray___int_int_int_ilPSP_MultidimensionalArray)_Lenght'></a>
`Lenght` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
<a name='BoSSS_Foundation_INonlinearSource_Source(double_ilPSP_MultidimensionalArray_ilPSP_MultidimensionalArray___int_int_int_ilPSP_MultidimensionalArray)_Output'></a>
`Output` [ilPSP.MultidimensionalArray](https://docs.microsoft.com/en-us/dotnet/api/ilPSP.MultidimensionalArray 'ilPSP.MultidimensionalArray')  
  
