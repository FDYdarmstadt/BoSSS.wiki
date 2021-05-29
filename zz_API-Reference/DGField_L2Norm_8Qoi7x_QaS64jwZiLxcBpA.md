#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation](BoSSS_Foundation.md 'BoSSS.Foundation').[DGField](DGField.md 'BoSSS.Foundation.DGField')
## DGField.L2Norm(CellMask) Method
L2 - norm of this field;  
This is a collective call, it must be invoked by all   
MPI processes within the communicator; internally, it invokes MPI_Allreduce;  
```csharp
public virtual double L2Norm(BoSSS.Foundation.Grid.CellMask CM);
```
#### Parameters
<a name='BoSSS_Foundation_DGField_L2Norm(BoSSS_Foundation_Grid_CellMask)_CM'></a>
`CM` [CellMask](CellMask.md 'BoSSS.Foundation.Grid.CellMask')  
optional cell mask  
  
#### Returns
[System.Double](https://docs.microsoft.com/en-us/dotnet/api/System.Double 'System.Double')  
on all invoking MPI processes, the L2 norm of  
this field;  
