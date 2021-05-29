#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation](BoSSS_Foundation.md 'BoSSS.Foundation').[SpatialOperator](SpatialOperator.md 'BoSSS.Foundation.SpatialOperator')
## SpatialOperator.Verify() Method
verifies all equation components;  
```csharp
protected internal void Verify();
```
### Remarks
if a component has an illegal configuration (e.g. it's arguments  
([ArgumentOrdering](IEquationComponent_ArgumentOrdering.md 'BoSSS.Foundation.IEquationComponent.ArgumentOrdering')) are not contained  
in the domain variable list ([DomainVar](SpatialOperator_DomainVar.md 'BoSSS.Foundation.SpatialOperator.DomainVar'))), an   
exception is thrown;  
