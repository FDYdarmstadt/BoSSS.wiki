#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Grid.RefElements](BoSSS_Foundation_Grid_RefElements.md 'BoSSS.Foundation.Grid.RefElements').[RefElement](RefElement.md 'BoSSS.Foundation.Grid.RefElements.RefElement')
## RefElement.IsWithin(double[], double) Method
Tests whether a point [pt](RefElement_IsWithin_rUdDhNOJfBRuesPGJBaFaQ.md#BoSSS_Foundation_Grid_RefElements_RefElement_IsWithin(double___double)_pt 'BoSSS.Foundation.Grid.RefElements.RefElement.IsWithin(double[], double).pt'), in local coordinates,  
lies within this simplex (with a tolerance given by  
[tolerance](RefElement_IsWithin_rUdDhNOJfBRuesPGJBaFaQ.md#BoSSS_Foundation_Grid_RefElements_RefElement_IsWithin(double___double)_tolerance 'BoSSS.Foundation.Grid.RefElements.RefElement.IsWithin(double[], double).tolerance')), i.e. is element of the convex hull  
of the [Vertices](RefElement_Vertices.md 'BoSSS.Foundation.Grid.RefElements.RefElement.Vertices')
```csharp
public abstract bool IsWithin(double[] pt, double tolerance);
```
#### Parameters
<a name='BoSSS_Foundation_Grid_RefElements_RefElement_IsWithin(double___double)_pt'></a>
`pt` [System.Double](https://docs.microsoft.com/en-us/dotnet/api/System.Double 'System.Double')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
  
<a name='BoSSS_Foundation_Grid_RefElements_RefElement_IsWithin(double___double)_tolerance'></a>
`tolerance` [System.Double](https://docs.microsoft.com/en-us/dotnet/api/System.Double 'System.Double')  
A (small) positive number giving the tolerance (again, in the local  
coordinate system) of the check.  
  
#### Returns
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
