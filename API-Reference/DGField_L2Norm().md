#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation](BoSSS_Foundation.md 'BoSSS.Foundation').[DGField](DGField.md 'BoSSS.Foundation.DGField')
## DGField.L2Norm() Method
L2 - norm of this field;  
This is a collective call, it must be invoked by all   
MPI processes within the communicator; internally, it invokes MPI_Allreduce;  
```csharp
public virtual double L2Norm();
```
#### Returns
[System.Double](https://docs.microsoft.com/en-us/dotnet/api/System.Double 'System.Double')  
