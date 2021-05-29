#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation](BoSSS_Foundation.md 'BoSSS.Foundation')
## INonlinearFlux Interface
specifies a nonlinear flux function; Equations   
containing that kind of flux can only be treated explicit.  
```csharp
public interface INonlinearFlux :
BoSSS.Foundation.IEquationComponent
```

Derived  
&#8627; [DerivativeFlux](DGField_DerivativeFlux.md 'BoSSS.Foundation.DGField.DerivativeFlux')  

Implements [IEquationComponent](IEquationComponent.md 'BoSSS.Foundation.IEquationComponent')  

| Methods | |
| :--- | :--- |
| [BorderEdgeFlux(double, int, MultidimensionalArray, MultidimensionalArray, bool, byte[], int, MultidimensionalArray[], int, int, MultidimensionalArray)](INonlinearFlux_BorderEdgeFlux_Pv9VKciNMmV_NWfaZpzZFw.md 'BoSSS.Foundation.INonlinearFlux.BorderEdgeFlux(double, int, ilPSP.MultidimensionalArray, ilPSP.MultidimensionalArray, bool, byte[], int, ilPSP.MultidimensionalArray[], int, int, ilPSP.MultidimensionalArray)') |  |
| [Flux(double, MultidimensionalArray, MultidimensionalArray[], int, int, MultidimensionalArray)](INonlinearFlux_Flux_PD5mwsu9tuAeu7W8kntmvQ.md 'BoSSS.Foundation.INonlinearFlux.Flux(double, ilPSP.MultidimensionalArray, ilPSP.MultidimensionalArray[], int, int, ilPSP.MultidimensionalArray)') |  |
| [InnerEdgeFlux(double, int, MultidimensionalArray, MultidimensionalArray, MultidimensionalArray[], MultidimensionalArray[], int, int, MultidimensionalArray)](INonlinearFlux_InnerEdgeFlux_1qFJDfqjtFS_IqqmfRkmDw.md 'BoSSS.Foundation.INonlinearFlux.InnerEdgeFlux(double, int, ilPSP.MultidimensionalArray, ilPSP.MultidimensionalArray, ilPSP.MultidimensionalArray[], ilPSP.MultidimensionalArray[], int, int, ilPSP.MultidimensionalArray)') |  |
