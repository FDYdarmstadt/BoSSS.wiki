#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation](BoSSS_Foundation.md 'BoSSS.Foundation').[ISpatialOperator](ISpatialOperator.md 'BoSSS.Foundation.ISpatialOperator')
## ISpatialOperator.ParameterUpdates Property
If set, used to update parameters before evaluation.  
Keep in mind: Here, multiple handlers can be added so it is not necessary to   
put the update of all parameter fields for the operator into one big piece of spaghetti code.  
Hence, it can be split among different handlers.  
```csharp
System.Collections.Generic.ICollection<BoSSS.Foundation.DelPartialParameterUpdate> ParameterUpdates { get; }
```
#### Property Value
[System.Collections.Generic.ICollection&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.ICollection-1 'System.Collections.Generic.ICollection`1')[DelPartialParameterUpdate(double, IReadOnlyDictionary&lt;string,DGField&gt;, IReadOnlyDictionary&lt;string,DGField&gt;)](BoSSS_Foundation_DelPartialParameterUpdate_JDfloIRS_L8hN0sdmqQ2lQ.md 'BoSSS.Foundation.DelPartialParameterUpdate(double, System.Collections.Generic.IReadOnlyDictionary&lt;string,BoSSS.Foundation.DGField&gt;, System.Collections.Generic.IReadOnlyDictionary&lt;string,BoSSS.Foundation.DGField&gt;)')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.ICollection-1 'System.Collections.Generic.ICollection`1')
### Remarks
Alternatively, equation components which implement [IParameterHandling](IParameterHandling.md 'BoSSS.Foundation.IParameterHandling') can be used ([MyParameterUpdate(DGField[], DGField[])](IParameterHandling_MyParameterUpdate_qOqcqvoOf8IIknEBP78qJA.md 'BoSSS.Foundation.IParameterHandling.MyParameterUpdate(BoSSS.Foundation.DGField[], BoSSS.Foundation.DGField[])')).  
