#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation](BoSSS_Foundation.md 'BoSSS.Foundation').[SpatialOperator](SpatialOperator.md 'BoSSS.Foundation.SpatialOperator')
## SpatialOperator.TemporalOperatorContainer Class
Used by [_GetJacobiOperator(int)](SpatialOperator__GetJacobiOperator_oSvxODJScMW8VsW5szbSqA.md 'BoSSS.Foundation.SpatialOperator._GetJacobiOperator(int)') to encalsulate the temporal operator  
of this operator (because of the ownership, the temporal operator cannot be reused).  
```csharp
private class SpatialOperator.TemporalOperatorContainer :
BoSSS.Foundation.ITemporalOperator
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; TemporalOperatorContainer  

Implements [ITemporalOperator](ITemporalOperator.md 'BoSSS.Foundation.ITemporalOperator')  

| Methods | |
| :--- | :--- |
| [Commit()](SpatialOperator_TemporalOperatorContainer_Commit().md 'BoSSS.Foundation.SpatialOperator.TemporalOperatorContainer.Commit()') | locks the configuration of the operator<br/> |
