#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation](BoSSS_Foundation.md 'BoSSS.Foundation').[SpatialOperator](SpatialOperator.md 'BoSSS.Foundation.SpatialOperator').[FDJacobianBuilder](SpatialOperator_FDJacobianBuilder.md 'BoSSS.Foundation.SpatialOperator.FDJacobianBuilder')
## SpatialOperator.FDJacobianBuilder.ExternalColorListsNeighbors Field
- 1st index: correlates to 1st index of [ColorLists](SpatialOperator_FDJacobianBuilder_ColorLists.md 'BoSSS.Foundation.SpatialOperator.FDJacobianBuilder.ColorLists')  
- 2nd index: correlates with 2nd index of [ExternalColorLists](SpatialOperator_FDJacobianBuilder_ExternalColorLists.md 'BoSSS.Foundation.SpatialOperator.FDJacobianBuilder.ExternalColorLists')  
- 3rd index: enumeration  
- content: a local cell index of some cell which is affected by an epsilon-distortion on some other processor; this determines the row index of the finite difference result into the Jacobian matrix  
```csharp
private int[][][] ExternalColorListsNeighbors;
```
#### Field Value
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')
