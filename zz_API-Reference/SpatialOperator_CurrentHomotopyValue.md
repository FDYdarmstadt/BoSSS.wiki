#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation](BoSSS_Foundation.md 'BoSSS.Foundation').[SpatialOperator](SpatialOperator.md 'BoSSS.Foundation.SpatialOperator')
## SpatialOperator.CurrentHomotopyValue Property
Can be used by a (most likely nonlinear) solver to walk along the homotopy path.  
Setting (to a different value) fires all [HomotopyUpdate](SpatialOperator_HomotopyUpdate.md 'BoSSS.Foundation.SpatialOperator.HomotopyUpdate') events  
```csharp
public double CurrentHomotopyValue { get; set; }
```
#### Property Value
[System.Double](https://docs.microsoft.com/en-us/dotnet/api/System.Double 'System.Double')

Implements [CurrentHomotopyValue](ISpatialOperator_CurrentHomotopyValue.md 'BoSSS.Foundation.ISpatialOperator.CurrentHomotopyValue')  
