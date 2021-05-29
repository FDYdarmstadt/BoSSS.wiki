#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation](BoSSS_Foundation.md 'BoSSS.Foundation')
## ITemporalOperator Interface
[TemporalOperator](ISpatialOperator_TemporalOperator.md 'BoSSS.Foundation.ISpatialOperator.TemporalOperator')
```csharp
public interface ITemporalOperator
```

Derived  
&#8627; [ConstantTemporalOperator](ConstantTemporalOperator.md 'BoSSS.Foundation.ConstantTemporalOperator')  
&#8627; [DependentTemporalOperator](DependentTemporalOperator.md 'BoSSS.Foundation.DependentTemporalOperator')  
&#8627; [TemporalOperatorContainer](SpatialOperator_TemporalOperatorContainer.md 'BoSSS.Foundation.SpatialOperator.TemporalOperatorContainer')  

| Methods | |
| :--- | :--- |
| [Commit()](ITemporalOperator_Commit().md 'BoSSS.Foundation.ITemporalOperator.Commit()') | finalizes the assembly of the operator;<br/>Can be called only once in the lifetime of this object.<br/>After calling this method, no adding/removing of equation components is possible.<br/> |
| [GetMassMatrixBuilder(UnsetteledCoordinateMapping, IList&lt;DGField&gt;, UnsetteledCoordinateMapping)](ITemporalOperator_GetMassMatrixBuilder_qNWsOkd2wbl+j79ahN1Kow.md 'BoSSS.Foundation.ITemporalOperator.GetMassMatrixBuilder(BoSSS.Foundation.UnsetteledCoordinateMapping, System.Collections.Generic.IList&lt;BoSSS.Foundation.DGField&gt;, BoSSS.Foundation.UnsetteledCoordinateMapping)') | Evaluation of the temporal operator matrix (aka. mass matrix).<br/> |
