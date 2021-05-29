#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation](BoSSS_Foundation.md 'BoSSS.Foundation')
## ISupportsJacobianComponent Interface
Interface for components that provide their derivative,  
required for Newton solvers  
(see [GetJacobiOperator(int)](SpatialOperator_GetJacobiOperator_gMZZeN9XDo+7RdDs5mdh0g.md 'BoSSS.Foundation.SpatialOperator.GetJacobiOperator(int)')).  
```csharp
public interface ISupportsJacobianComponent
```

| Methods | |
| :--- | :--- |
| [GetJacobianComponents(int)](ISupportsJacobianComponent_GetJacobianComponents_gKDwkSluwNKvUDh_oU4pwg.md 'BoSSS.Foundation.ISupportsJacobianComponent.GetJacobianComponents(int)') | A collection of components which in sum for the derivative of this component;<br/>For (bi-) linear components, this is usually the flux itself.<br/> |
