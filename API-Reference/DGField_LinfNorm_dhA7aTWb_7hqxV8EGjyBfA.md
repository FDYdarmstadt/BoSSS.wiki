#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation](BoSSS_Foundation.md 'BoSSS.Foundation').[DGField](DGField.md 'BoSSS.Foundation.DGField')
## DGField.LinfNorm(CellMask) Method
L-infinity - norm of this field;<br />  
This is a collective call, it must be invoked by all   
MPI processes within the communicator; internally, it invokes MPI_Allreduce;  
```csharp
public double LinfNorm(BoSSS.Foundation.Grid.CellMask cm=null);
```
#### Parameters
<a name='BoSSS_Foundation_DGField_LinfNorm(BoSSS_Foundation_Grid_CellMask)_cm'></a>
`cm` [CellMask](CellMask.md 'BoSSS.Foundation.Grid.CellMask')  
  
#### Returns
[System.Double](https://docs.microsoft.com/en-us/dotnet/api/System.Double 'System.Double')  
on all invoking MPI processes, the L-inv norm of  
this field (over all processors);  
### Remarks
to find the maximum value, this field is evaluated on each vertex and the center of the simplex.  
