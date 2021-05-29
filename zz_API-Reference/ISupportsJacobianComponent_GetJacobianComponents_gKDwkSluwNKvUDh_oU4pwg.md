#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation](BoSSS_Foundation.md 'BoSSS.Foundation').[ISupportsJacobianComponent](ISupportsJacobianComponent.md 'BoSSS.Foundation.ISupportsJacobianComponent')
## ISupportsJacobianComponent.GetJacobianComponents(int) Method
A collection of components which in sum for the derivative of this component;  
For (bi-) linear components, this is usually the flux itself.  
```csharp
BoSSS.Foundation.IEquationComponent[] GetJacobianComponents(int SpatialDimension);
```
#### Parameters
<a name='BoSSS_Foundation_ISupportsJacobianComponent_GetJacobianComponents(int)_SpatialDimension'></a>
`SpatialDimension` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
#### Returns
[IEquationComponent](IEquationComponent.md 'BoSSS.Foundation.IEquationComponent')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
