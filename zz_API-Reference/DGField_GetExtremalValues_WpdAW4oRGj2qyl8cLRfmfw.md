#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation](BoSSS_Foundation.md 'BoSSS.Foundation').[DGField](DGField.md 'BoSSS.Foundation.DGField')
## DGField.GetExtremalValues(double, double, long, long, CellMask) Method
Returns the minimum and the maximum value of the DG field  
This is a collective call, it must be invoked by all   
MPI processes within the communicator; internally, it invokes MPI_Allreduce;  
```csharp
public void GetExtremalValues(out double min, out double max, out long jMinGlob, out long jMaxGlob, BoSSS.Foundation.Grid.CellMask cm=null);
```
#### Parameters
<a name='BoSSS_Foundation_DGField_GetExtremalValues(double_double_long_long_BoSSS_Foundation_Grid_CellMask)_min'></a>
`min` [System.Double](https://docs.microsoft.com/en-us/dotnet/api/System.Double 'System.Double')  
on all invoking MPI processes, the minimum value (over all processors) of  
this field;  
  
<a name='BoSSS_Foundation_DGField_GetExtremalValues(double_double_long_long_BoSSS_Foundation_Grid_CellMask)_max'></a>
`max` [System.Double](https://docs.microsoft.com/en-us/dotnet/api/System.Double 'System.Double')  
on all invoking MPI processes, the maximum value (over all processors) of  
this field;  
  
<a name='BoSSS_Foundation_DGField_GetExtremalValues(double_double_long_long_BoSSS_Foundation_Grid_CellMask)_jMinGlob'></a>
`jMinGlob` [System.Int64](https://docs.microsoft.com/en-us/dotnet/api/System.Int64 'System.Int64')  
global cell index in which the maximum value [min](DGField_GetExtremalValues_WpdAW4oRGj2qyl8cLRfmfw.md#BoSSS_Foundation_DGField_GetExtremalValues(double_double_long_long_BoSSS_Foundation_Grid_CellMask)_min 'BoSSS.Foundation.DGField.GetExtremalValues(double, double, long, long, BoSSS.Foundation.Grid.CellMask).min') was found  
  
<a name='BoSSS_Foundation_DGField_GetExtremalValues(double_double_long_long_BoSSS_Foundation_Grid_CellMask)_jMaxGlob'></a>
`jMaxGlob` [System.Int64](https://docs.microsoft.com/en-us/dotnet/api/System.Int64 'System.Int64')  
global cell index in which the maximum value [max](DGField_GetExtremalValues_WpdAW4oRGj2qyl8cLRfmfw.md#BoSSS_Foundation_DGField_GetExtremalValues(double_double_long_long_BoSSS_Foundation_Grid_CellMask)_max 'BoSSS.Foundation.DGField.GetExtremalValues(double, double, long, long, BoSSS.Foundation.Grid.CellMask).max') was found  
  
<a name='BoSSS_Foundation_DGField_GetExtremalValues(double_double_long_long_BoSSS_Foundation_Grid_CellMask)_cm'></a>
`cm` [CellMask](CellMask.md 'BoSSS.Foundation.Grid.CellMask')  
optional domain restriction  
  
### Remarks
to find the maximum value, this field is evaluated on each vertex and the center of the simplex.  
