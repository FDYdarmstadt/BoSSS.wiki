#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation](BoSSS_Foundation.md 'BoSSS.Foundation').[ITemporalOperator](ITemporalOperator.md 'BoSSS.Foundation.ITemporalOperator')
## ITemporalOperator.Commit() Method
finalizes the assembly of the operator;  
Can be called only once in the lifetime of this object.  
After calling this method, no adding/removing of equation components is possible.  
```csharp
void Commit();
```
