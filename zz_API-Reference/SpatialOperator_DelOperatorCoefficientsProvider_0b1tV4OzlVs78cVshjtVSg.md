#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation](BoSSS_Foundation.md 'BoSSS.Foundation').[SpatialOperator](SpatialOperator.md 'BoSSS.Foundation.SpatialOperator')
## SpatialOperator.DelOperatorCoefficientsProvider(IGridData, double) Delegate
[OperatorCoefficientsProvider](SpatialOperator_OperatorCoefficientsProvider.md 'BoSSS.Foundation.SpatialOperator.OperatorCoefficientsProvider')
```csharp
public delegate BoSSS.Foundation.CoefficientSet SpatialOperator.DelOperatorCoefficientsProvider(BoSSS.Foundation.Grid.IGridData g, double time);
```
#### Parameters
<a name='BoSSS_Foundation_SpatialOperator_DelOperatorCoefficientsProvider(BoSSS_Foundation_Grid_IGridData_double)_g'></a>
`g` [IGridData](IGridData.md 'BoSSS.Foundation.Grid.IGridData')  
grid on which the operator is evaluated
  
<a name='BoSSS_Foundation_SpatialOperator_DelOperatorCoefficientsProvider(BoSSS_Foundation_Grid_IGridData_double)_time'></a>
`time` [System.Double](https://docs.microsoft.com/en-us/dotnet/api/System.Double 'System.Double')  
current physical time
  
#### Returns
[CoefficientSet](CoefficientSet.md 'BoSSS.Foundation.CoefficientSet')  
instance of [CoefficientSet](CoefficientSet.md 'BoSSS.Foundation.CoefficientSet') (or some derivative class)
