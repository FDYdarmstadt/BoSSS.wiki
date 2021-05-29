#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation](BoSSS_Foundation.md 'BoSSS.Foundation').[DGField](DGField.md 'BoSSS.Foundation.DGField')
## DGField.ProbeAt(double[]) Method
evaluates this field at a point given in global coordinates; this  
function is very expensive, read remarks!!! This method is  
MPI-collective.  
```csharp
public double ProbeAt(params double[] _inp);
```
#### Parameters
<a name='BoSSS_Foundation_DGField_ProbeAt(double__)__inp'></a>
`_inp` [System.Double](https://docs.microsoft.com/en-us/dotnet/api/System.Double 'System.Double')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
global (!!!) coordinates  
  
#### Returns
[System.Double](https://docs.microsoft.com/en-us/dotnet/api/System.Double 'System.Double')  
### Remarks
This function is very expensive, and it should be only used for  
probing (in post-processing or for debugging) at a handful of  
points.  
