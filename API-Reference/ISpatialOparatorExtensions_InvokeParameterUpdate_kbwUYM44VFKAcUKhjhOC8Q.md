#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation](BoSSS_Foundation.md 'BoSSS.Foundation').[ISpatialOparatorExtensions](ISpatialOparatorExtensions.md 'BoSSS.Foundation.ISpatialOparatorExtensions')
## ISpatialOparatorExtensions.InvokeParameterUpdate(ISpatialOperator, double, DGField[], DGField[]) Method
Involves all [ParameterUpdates](ISpatialOperator_ParameterUpdates.md 'BoSSS.Foundation.ISpatialOperator.ParameterUpdates') events   
and all [MyParameterUpdate(DGField[], DGField[])](IParameterHandling_MyParameterUpdate_qOqcqvoOf8IIknEBP78qJA.md 'BoSSS.Foundation.IParameterHandling.MyParameterUpdate(BoSSS.Foundation.DGField[], BoSSS.Foundation.DGField[])') methods in the operators equation components   
in order to allocate operator storage.  
```csharp
public static void InvokeParameterUpdate(this BoSSS.Foundation.ISpatialOperator op, double time, BoSSS.Foundation.DGField[] __DomainFields, BoSSS.Foundation.DGField[] __ParameterFields);
```
#### Parameters
<a name='BoSSS_Foundation_ISpatialOparatorExtensions_InvokeParameterUpdate(BoSSS_Foundation_ISpatialOperator_double_BoSSS_Foundation_DGField___BoSSS_Foundation_DGField__)_op'></a>
`op` [ISpatialOperator](ISpatialOperator.md 'BoSSS.Foundation.ISpatialOperator')  
  
<a name='BoSSS_Foundation_ISpatialOparatorExtensions_InvokeParameterUpdate(BoSSS_Foundation_ISpatialOperator_double_BoSSS_Foundation_DGField___BoSSS_Foundation_DGField__)_time'></a>
`time` [System.Double](https://docs.microsoft.com/en-us/dotnet/api/System.Double 'System.Double')  
  
<a name='BoSSS_Foundation_ISpatialOparatorExtensions_InvokeParameterUpdate(BoSSS_Foundation_ISpatialOperator_double_BoSSS_Foundation_DGField___BoSSS_Foundation_DGField__)___DomainFields'></a>
`__DomainFields` [DGField](DGField.md 'BoSSS.Foundation.DGField')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
  
<a name='BoSSS_Foundation_ISpatialOparatorExtensions_InvokeParameterUpdate(BoSSS_Foundation_ISpatialOperator_double_BoSSS_Foundation_DGField___BoSSS_Foundation_DGField__)___ParameterFields'></a>
`__ParameterFields` [DGField](DGField.md 'BoSSS.Foundation.DGField')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
  
