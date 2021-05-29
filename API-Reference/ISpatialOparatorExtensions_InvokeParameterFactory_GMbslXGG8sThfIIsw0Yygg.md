#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation](BoSSS_Foundation.md 'BoSSS.Foundation').[ISpatialOparatorExtensions](ISpatialOparatorExtensions.md 'BoSSS.Foundation.ISpatialOparatorExtensions')
## ISpatialOparatorExtensions.InvokeParameterFactory(ISpatialOperator, IEnumerable&lt;DGField&gt;) Method
Involves all [ParameterFactories](ISpatialOperator_ParameterFactories.md 'BoSSS.Foundation.ISpatialOperator.ParameterFactories') events   
and all [MyParameterAlloc(DGField[])](IParameterHandling_MyParameterAlloc_dSGnNG8zO7B11Gc1RlkbfA.md 'BoSSS.Foundation.IParameterHandling.MyParameterAlloc(BoSSS.Foundation.DGField[])') methods in the operators equation components   
in order to allocate operator storage.  
```csharp
public static BoSSS.Foundation.DGField[] InvokeParameterFactory(this BoSSS.Foundation.ISpatialOperator op, System.Collections.Generic.IEnumerable<BoSSS.Foundation.DGField> __DomainFields);
```
#### Parameters
<a name='BoSSS_Foundation_ISpatialOparatorExtensions_InvokeParameterFactory(BoSSS_Foundation_ISpatialOperator_System_Collections_Generic_IEnumerable_BoSSS_Foundation_DGField_)_op'></a>
`op` [ISpatialOperator](ISpatialOperator.md 'BoSSS.Foundation.ISpatialOperator')  
  
<a name='BoSSS_Foundation_ISpatialOparatorExtensions_InvokeParameterFactory(BoSSS_Foundation_ISpatialOperator_System_Collections_Generic_IEnumerable_BoSSS_Foundation_DGField_)___DomainFields'></a>
`__DomainFields` [System.Collections.Generic.IEnumerable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')[DGField](DGField.md 'BoSSS.Foundation.DGField')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')  
  
#### Returns
[DGField](DGField.md 'BoSSS.Foundation.DGField')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
