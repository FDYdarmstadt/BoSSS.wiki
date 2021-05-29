#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation](BoSSS_Foundation.md 'BoSSS.Foundation').[SpatialOperator](SpatialOperator.md 'BoSSS.Foundation.SpatialOperator').[FDJacobianBuilder](SpatialOperator_FDJacobianBuilder.md 'BoSSS.Foundation.SpatialOperator.FDJacobianBuilder')
## SpatialOperator.FDJacobianBuilder.ExternalColorLists Field
Cells which are distorted on an other processor, but influence the result on this processor  
- 1st index: correlates to 1st index of [ColorLists](SpatialOperator_FDJacobianBuilder_ColorLists.md 'BoSSS.Foundation.SpatialOperator.FDJacobianBuilder.ColorLists')  
- 2nd index: enumeration of cells  
- content: some external cell index; this determines the column index of the finite difference result into the Jacobian matrix  
```csharp
private int[][] ExternalColorLists;
```
#### Field Value
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')
