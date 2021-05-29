#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation](BoSSS_Foundation.md 'BoSSS.Foundation').[ISpatialOperator](ISpatialOperator.md 'BoSSS.Foundation.ISpatialOperator')
## ISpatialOperator.ParameterFactories Property
Can be used to implement the allocation of DG fields to store parameter values.  
```csharp
System.Collections.Generic.ICollection<BoSSS.Foundation.DelParameterFactory> ParameterFactories { get; }
```
#### Property Value
[System.Collections.Generic.ICollection&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.ICollection-1 'System.Collections.Generic.ICollection`1')[DelParameterFactory(IReadOnlyDictionary&lt;string,DGField&gt;)](BoSSS_Foundation_DelParameterFactory_edBhXx2PRaV03DfxBHLd0A.md 'BoSSS.Foundation.DelParameterFactory(System.Collections.Generic.IReadOnlyDictionary&lt;string,BoSSS.Foundation.DGField&gt;)')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.ICollection-1 'System.Collections.Generic.ICollection`1')
### Remarks
Alternatively, equation components which implement [IParameterHandling](IParameterHandling.md 'BoSSS.Foundation.IParameterHandling') can be used ([MyParameterAlloc(DGField[])](IParameterHandling_MyParameterAlloc_dSGnNG8zO7B11Gc1RlkbfA.md 'BoSSS.Foundation.IParameterHandling.MyParameterAlloc(BoSSS.Foundation.DGField[])')).  
