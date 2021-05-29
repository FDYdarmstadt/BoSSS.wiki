#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation](BoSSS_Foundation.md 'BoSSS.Foundation')
## DependentTemporalOperator Class
Temporal operator which is fully customizable, i.e. can be configured through [EquationComponents](DependentTemporalOperator_EquationComponents.md 'BoSSS.Foundation.DependentTemporalOperator.EquationComponents')  
in analog fashion to the spatial operator.  
```csharp
public class DependentTemporalOperator :
BoSSS.Foundation.ITemporalOperator
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; DependentTemporalOperator  

Implements [ITemporalOperator](ITemporalOperator.md 'BoSSS.Foundation.ITemporalOperator')  

| Constructors | |
| :--- | :--- |
| [DependentTemporalOperator(SpatialOperator)](DependentTemporalOperator__ctor_NX8DBU_I2LlNhVXMnHTlYg.md 'BoSSS.Foundation.DependentTemporalOperator.DependentTemporalOperator(BoSSS.Foundation.SpatialOperator)') | ctor-<br/> |

| Properties | |
| :--- | :--- |
| [EquationComponents](DependentTemporalOperator_EquationComponents.md 'BoSSS.Foundation.DependentTemporalOperator.EquationComponents') | Components of the Mass matrix<br/> |

| Methods | |
| :--- | :--- |
| [Commit()](DependentTemporalOperator_Commit().md 'BoSSS.Foundation.DependentTemporalOperator.Commit()') | locks the configuration of the operator<br/> |
| [GetMassMatrixBuilder(UnsetteledCoordinateMapping, IList&lt;DGField&gt;, UnsetteledCoordinateMapping)](DependentTemporalOperator_GetMassMatrixBuilder__tdvA1SPP7zBCwkVH9nxHQ.md 'BoSSS.Foundation.DependentTemporalOperator.GetMassMatrixBuilder(BoSSS.Foundation.UnsetteledCoordinateMapping, System.Collections.Generic.IList&lt;BoSSS.Foundation.DGField&gt;, BoSSS.Foundation.UnsetteledCoordinateMapping)') | as defined by interface<br/> |
