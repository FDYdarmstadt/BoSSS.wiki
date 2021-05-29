#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation](BoSSS_Foundation.md 'BoSSS.Foundation')
## DelPartialParameterUpdate(double, IReadOnlyDictionary&lt;string,DGField&gt;, IReadOnlyDictionary&lt;string,DGField&gt;) Delegate
Update of parameter fields (e.g. when computing finite difference Jacobian, see e.g. [GetFDJacobianBuilder(IList&lt;DGField&gt;, IList&lt;DGField&gt;, UnsetteledCoordinateMapping)](SpatialOperator_GetFDJacobianBuilder_g_h3c6273PwVoSTDHKbNDw.md 'BoSSS.Foundation.SpatialOperator.GetFDJacobianBuilder(System.Collections.Generic.IList&lt;BoSSS.Foundation.DGField&gt;, System.Collections.Generic.IList&lt;BoSSS.Foundation.DGField&gt;, BoSSS.Foundation.UnsetteledCoordinateMapping)')),  
event used in [ParameterUpdates](ISpatialOperator_ParameterUpdates.md 'BoSSS.Foundation.ISpatialOperator.ParameterUpdates').  
```csharp
public delegate void DelPartialParameterUpdate(double phystime, System.Collections.Generic.IReadOnlyDictionary<string,BoSSS.Foundation.DGField> DomainVarFields, System.Collections.Generic.IReadOnlyDictionary<string,BoSSS.Foundation.DGField> ParameterVarFields);
```
#### Parameters
<a name='BoSSS_Foundation_DelPartialParameterUpdate(double_System_Collections_Generic_IReadOnlyDictionary_string_BoSSS_Foundation_DGField__System_Collections_Generic_IReadOnlyDictionary_string_BoSSS_Foundation_DGField_)_phystime'></a>
`phystime` [System.Double](https://docs.microsoft.com/en-us/dotnet/api/System.Double 'System.Double')  
physical timestamp  
  
<a name='BoSSS_Foundation_DelPartialParameterUpdate(double_System_Collections_Generic_IReadOnlyDictionary_string_BoSSS_Foundation_DGField__System_Collections_Generic_IReadOnlyDictionary_string_BoSSS_Foundation_DGField_)_DomainVarFields'></a>
`DomainVarFields` [System.Collections.Generic.IReadOnlyDictionary&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IReadOnlyDictionary-2 'System.Collections.Generic.IReadOnlyDictionary`2')[System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IReadOnlyDictionary-2 'System.Collections.Generic.IReadOnlyDictionary`2')[DGField](DGField.md 'BoSSS.Foundation.DGField')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IReadOnlyDictionary-2 'System.Collections.Generic.IReadOnlyDictionary`2')  
Input fields, current state of domain variables.  
- key: variable name as defined by the operator ([DomainVar](ISpatialOperator_DomainVar.md 'BoSSS.Foundation.ISpatialOperator.DomainVar'))  
- value: DG field to store the respective state  
  
<a name='BoSSS_Foundation_DelPartialParameterUpdate(double_System_Collections_Generic_IReadOnlyDictionary_string_BoSSS_Foundation_DGField__System_Collections_Generic_IReadOnlyDictionary_string_BoSSS_Foundation_DGField_)_ParameterVarFields'></a>
`ParameterVarFields` [System.Collections.Generic.IReadOnlyDictionary&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IReadOnlyDictionary-2 'System.Collections.Generic.IReadOnlyDictionary`2')[System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IReadOnlyDictionary-2 'System.Collections.Generic.IReadOnlyDictionary`2')[DGField](DGField.md 'BoSSS.Foundation.DGField')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IReadOnlyDictionary-2 'System.Collections.Generic.IReadOnlyDictionary`2')  
Output fields, updated states of parameter fields  
- key: variable name as defined by the operator ([ParameterVar](ISpatialOperator_ParameterVar.md 'BoSSS.Foundation.ISpatialOperator.ParameterVar'))  
- value: DG field to store the respective state  
  
### Remarks
Note:  
1. Alternatively, equation components which implement [IParameterHandling](IParameterHandling.md 'BoSSS.Foundation.IParameterHandling') can be used.  
2. For an <em>event</em>, such as [ParameterUpdates](ISpatialOperator_ParameterUpdates.md 'BoSSS.Foundation.ISpatialOperator.ParameterUpdates') multiple handlers can be added so it is not necessary to   
   put the update of all parameter fields for the operator into one big piece of spaghetti code.  
   Hence, it can be split among different handlers.  
