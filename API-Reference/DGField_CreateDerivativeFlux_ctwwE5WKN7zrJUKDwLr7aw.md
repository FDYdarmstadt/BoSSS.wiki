#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation](BoSSS_Foundation.md 'BoSSS.Foundation').[DGField](DGField.md 'BoSSS.Foundation.DGField')
## DGField.CreateDerivativeFlux(int, string) Method
used by [DerivativeByFlux(double, DGField, int, SubGrid, SubGridBoundaryModes)](DGField_DerivativeByFlux_eZe51zEEWLb2c6wGDTQ2zw.md 'BoSSS.Foundation.DGField.DerivativeByFlux(double, BoSSS.Foundation.DGField, int, BoSSS.Foundation.Grid.SubGrid, BoSSS.Foundation.SubGridBoundaryModes)') to create an instance of  
[DerivativeFlux](DGField_DerivativeFlux.md 'BoSSS.Foundation.DGField.DerivativeFlux'); Override this method to use  
[DerivativeByFlux(double, DGField, int, SubGrid, SubGridBoundaryModes)](DGField_DerivativeByFlux_eZe51zEEWLb2c6wGDTQ2zw.md 'BoSSS.Foundation.DGField.DerivativeByFlux(double, BoSSS.Foundation.DGField, int, BoSSS.Foundation.Grid.SubGrid, BoSSS.Foundation.SubGridBoundaryModes)') with your own flux implementation.  
```csharp
protected virtual BoSSS.Foundation.INonlinearFlux CreateDerivativeFlux(int d, string Identification);
```
#### Parameters
<a name='BoSSS_Foundation_DGField_CreateDerivativeFlux(int_string)_d'></a>
`d` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
spatial direction of the derivation: 0 for derivation in  
x-direction, 1 for y-direction, ...  
  
<a name='BoSSS_Foundation_DGField_CreateDerivativeFlux(int_string)_Identification'></a>
`Identification` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
not used
  
#### Returns
[INonlinearFlux](INonlinearFlux.md 'BoSSS.Foundation.INonlinearFlux')  
