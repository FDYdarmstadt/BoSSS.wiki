#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Grid.RefElements](BoSSS_Foundation_Grid_RefElements.md 'BoSSS.Foundation.Grid.RefElements').[RefElement](RefElement.md 'BoSSS.Foundation.Grid.RefElements.RefElement')
## RefElement.ClosestPoint(double[], double[]) Method
Computes, for point [pt_in](RefElement_ClosestPoint_gZ8UeuBsZ5ihhvTUi6Xk4A.md#BoSSS_Foundation_Grid_RefElements_RefElement_ClosestPoint(double___double__)_pt_in 'BoSSS.Foundation.Grid.RefElements.RefElement.ClosestPoint(double[], double[]).pt_in'), the closest point on  
the boundary of the reference element ([pt_out](RefElement_ClosestPoint_gZ8UeuBsZ5ihhvTUi6Xk4A.md#BoSSS_Foundation_Grid_RefElements_RefElement_ClosestPoint(double___double__)_pt_out 'BoSSS.Foundation.Grid.RefElements.RefElement.ClosestPoint(double[], double[]).pt_out')).  
```csharp
public double ClosestPoint(double[] pt_in, double[] pt_out);
```
#### Parameters
<a name='BoSSS_Foundation_Grid_RefElements_RefElement_ClosestPoint(double___double__)_pt_in'></a>
`pt_in` [System.Double](https://docs.microsoft.com/en-us/dotnet/api/System.Double 'System.Double')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
input; some point in local cell coordinates  
  
<a name='BoSSS_Foundation_Grid_RefElements_RefElement_ClosestPoint(double___double__)_pt_out'></a>
`pt_out` [System.Double](https://docs.microsoft.com/en-us/dotnet/api/System.Double 'System.Double')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
output; closest point on reference element boundary, in local  
coordinates.  
  
#### Returns
[System.Double](https://docs.microsoft.com/en-us/dotnet/api/System.Double 'System.Double')  
the distance
