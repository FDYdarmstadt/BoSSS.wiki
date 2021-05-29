#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation](BoSSS_Foundation.md 'BoSSS.Foundation').[ISpatialOperator](ISpatialOperator.md 'BoSSS.Foundation.ISpatialOperator')
## ISpatialOperator.GetJacobiOperator(int) Method
An operator which computes the Jacobian matrix of this operator.  
All components in this operator need to implement the [ISupportsJacobianComponent](ISupportsJacobianComponent.md 'BoSSS.Foundation.ISupportsJacobianComponent') interface in order to support this operation.  
```csharp
BoSSS.Foundation.ISpatialOperator GetJacobiOperator(int SpatialDimension);
```
#### Parameters
<a name='BoSSS_Foundation_ISpatialOperator_GetJacobiOperator(int)_SpatialDimension'></a>
`SpatialDimension` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
#### Returns
[ISpatialOperator](ISpatialOperator.md 'BoSSS.Foundation.ISpatialOperator')  
