#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation](BoSSS_Foundation.md 'BoSSS.Foundation').[ISpatialOperator](ISpatialOperator.md 'BoSSS.Foundation.ISpatialOperator')
## ISpatialOperator.TemporalOperator Property
Specification of the temporal operator, i.e. the mass matrix.  
Null defers to a steady-state system.  
Setting is only available before calling [Commit()](ISpatialOperator_Commit().md 'BoSSS.Foundation.ISpatialOperator.Commit()').  
```csharp
BoSSS.Foundation.ITemporalOperator TemporalOperator { get; set; }
```
#### Property Value
[ITemporalOperator](ITemporalOperator.md 'BoSSS.Foundation.ITemporalOperator')
