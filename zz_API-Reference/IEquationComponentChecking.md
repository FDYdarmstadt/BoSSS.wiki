#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation](BoSSS_Foundation.md 'BoSSS.Foundation')
## IEquationComponentChecking Interface
Additional hints for checking the implementation  
```csharp
public interface IEquationComponentChecking :
BoSSS.Foundation.IEquationComponent
```

Implements [IEquationComponent](IEquationComponent.md 'BoSSS.Foundation.IEquationComponent')  

| Properties | |
| :--- | :--- |
| [IgnoreVectorizedImplementation](IEquationComponentChecking_IgnoreVectorizedImplementation.md 'BoSSS.Foundation.IEquationComponentChecking.IgnoreVectorizedImplementation') | Only for performance measurements of the vectorized implementations (e.g. [INonlinVolumeForm_V](INonlinVolumeForm_V.md 'BoSSS.Foundation.INonlinVolumeForm_V'), [IVolumeForm_UxV](IVolumeForm_UxV.md 'BoSSS.Foundation.IVolumeForm_UxV'), etc.)<br/>against the base implementation ([IVolumeForm](IVolumeForm.md 'BoSSS.Foundation.IVolumeForm'), [IEdgeForm](IEdgeForm.md 'BoSSS.Foundation.IEdgeForm')):<br/>If true, the base implementation will be used even if a vectorized version is provided.<br/> |
