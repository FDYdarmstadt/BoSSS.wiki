#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation](BoSSS_Foundation.md 'BoSSS.Foundation').[IEquationComponentChecking](IEquationComponentChecking.md 'BoSSS.Foundation.IEquationComponentChecking')
## IEquationComponentChecking.IgnoreVectorizedImplementation Property
Only for performance measurements of the vectorized implementations (e.g. [INonlinVolumeForm_V](INonlinVolumeForm_V.md 'BoSSS.Foundation.INonlinVolumeForm_V'), [IVolumeForm_UxV](IVolumeForm_UxV.md 'BoSSS.Foundation.IVolumeForm_UxV'), etc.)  
against the base implementation ([IVolumeForm](IVolumeForm.md 'BoSSS.Foundation.IVolumeForm'), [IEdgeForm](IEdgeForm.md 'BoSSS.Foundation.IEdgeForm')):  
If true, the base implementation will be used even if a vectorized version is provided.  
```csharp
bool IgnoreVectorizedImplementation { get; }
```
#### Property Value
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')
