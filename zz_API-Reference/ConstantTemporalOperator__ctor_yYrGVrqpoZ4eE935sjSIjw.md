#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation](BoSSS_Foundation.md 'BoSSS.Foundation').[ConstantTemporalOperator](ConstantTemporalOperator.md 'BoSSS.Foundation.ConstantTemporalOperator')
## ConstantTemporalOperator.ConstantTemporalOperator(SpatialOperator, double[]) Constructor
Ctor  
```csharp
public ConstantTemporalOperator(BoSSS.Foundation.SpatialOperator __owner, double[] diagonal);
```
#### Parameters
<a name='BoSSS_Foundation_ConstantTemporalOperator_ConstantTemporalOperator(BoSSS_Foundation_SpatialOperator_double__)___owner'></a>
`__owner` [SpatialOperator](SpatialOperator.md 'BoSSS.Foundation.SpatialOperator')  
  
<a name='BoSSS_Foundation_ConstantTemporalOperator_ConstantTemporalOperator(BoSSS_Foundation_SpatialOperator_double__)_diagonal'></a>
`diagonal` [System.Double](https://docs.microsoft.com/en-us/dotnet/api/System.Double 'System.Double')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
Matrix diagonal per variable, i.e. if [__owner](ConstantTemporalOperator__ctor_yYrGVrqpoZ4eE935sjSIjw.md#BoSSS_Foundation_ConstantTemporalOperator_ConstantTemporalOperator(BoSSS_Foundation_SpatialOperator_double__)___owner 'BoSSS.Foundation.ConstantTemporalOperator.ConstantTemporalOperator(BoSSS.Foundation.SpatialOperator, double[]).__owner') has 4 domain and 4 codomain variables,  
this must have 4 entries too, providing a single factor for the temporal derivative of each equation.  
  
