#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation](BoSSS_Foundation.md 'BoSSS.Foundation')
## LinearizationHint Enum
A hint for implicit solvers, which linearization of the operator should be used  
```csharp
public enum LinearizationHint

```
#### Fields
<a name='BoSSS_Foundation_LinearizationHint_AdHoc'></a>
`AdHoc` 0  
Use the ad-hoc matrix builder (default)  
  
<a name='BoSSS_Foundation_LinearizationHint_FDJacobi'></a>
`FDJacobi` 2  
compute a finite-differnce Jacobian of the operator  
  
<a name='BoSSS_Foundation_LinearizationHint_GetJacobiOperator'></a>
`GetJacobiOperator` 1  
Employ the [GetJacobiOperator(int)](ISpatialOperator_GetJacobiOperator_zU_6OB4AJaBbyOleTuWE4w.md 'BoSSS.Foundation.ISpatialOperator.GetJacobiOperator(int)')
  
