#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation](BoSSS_Foundation.md 'BoSSS.Foundation')
## DelParameterFactory(IReadOnlyDictionary&lt;string,DGField&gt;) Delegate
Factory for the allocation of storage for storing the parameters for this component  
(alternatively, [MyParameterAlloc(DGField[])](IParameterHandling_MyParameterAlloc_dSGnNG8zO7B11Gc1RlkbfA.md 'BoSSS.Foundation.IParameterHandling.MyParameterAlloc(BoSSS.Foundation.DGField[])') can be used.)  
```csharp
public delegate (string ParameterName,BoSSS.Foundation.DGField ParamField)[] DelParameterFactory(System.Collections.Generic.IReadOnlyDictionary<string,BoSSS.Foundation.DGField> DomainVarFields);
```
#### Parameters
<a name='BoSSS_Foundation_DelParameterFactory(System_Collections_Generic_IReadOnlyDictionary_string_BoSSS_Foundation_DGField_)_DomainVarFields'></a>
`DomainVarFields` [System.Collections.Generic.IReadOnlyDictionary&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IReadOnlyDictionary-2 'System.Collections.Generic.IReadOnlyDictionary`2')[System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IReadOnlyDictionary-2 'System.Collections.Generic.IReadOnlyDictionary`2')[DGField](DGField.md 'BoSSS.Foundation.DGField')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IReadOnlyDictionary-2 'System.Collections.Generic.IReadOnlyDictionary`2')  
  
#### Returns
[&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.ValueTuple 'System.ValueTuple')[System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')[,](https://docs.microsoft.com/en-us/dotnet/api/System.ValueTuple 'System.ValueTuple')[DGField](DGField.md 'BoSSS.Foundation.DGField')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.ValueTuple 'System.ValueTuple')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
a list of pairs, containing:  
- parameter name: must match one name in [ParameterVar](ISpatialOperator_ParameterVar.md 'BoSSS.Foundation.ISpatialOperator.ParameterVar')  
- a DG field to store the respective parameter  
