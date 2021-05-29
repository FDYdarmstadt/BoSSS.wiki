#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation](BoSSS_Foundation.md 'BoSSS.Foundation')
## INonlinearFluxEx Interface
specifies a nonlinear flux function; Equations   
containing that kind of flux can only be treated explicit.  
It differs from [INonlinearFlux](INonlinearFlux.md 'BoSSS.Foundation.INonlinearFlux')
```csharp
public interface INonlinearFluxEx :
BoSSS.Foundation.IEquationComponent
```

Implements [IEquationComponent](IEquationComponent.md 'BoSSS.Foundation.IEquationComponent')  

| Methods | |
| :--- | :--- |
| [BorderEdgeFlux(double, int, MultidimensionalArray, MultidimensionalArray, bool, byte[], int, MultidimensionalArray[], MultidimensionalArray[], int, int, MultidimensionalArray)](INonlinearFluxEx_BorderEdgeFlux_aTly7oZZMVTrZRdROTGrxg.md 'BoSSS.Foundation.INonlinearFluxEx.BorderEdgeFlux(double, int, ilPSP.MultidimensionalArray, ilPSP.MultidimensionalArray, bool, byte[], int, ilPSP.MultidimensionalArray[], ilPSP.MultidimensionalArray[], int, int, ilPSP.MultidimensionalArray)') | Numerical flux at edges on the boundary of the physical domain<br/> |
| [Flux(double, MultidimensionalArray, MultidimensionalArray[], int, int, MultidimensionalArray, int)](INonlinearFluxEx_Flux_ejjiqhXrwXWaD8FEDYpp0A.md 'BoSSS.Foundation.INonlinearFluxEx.Flux(double, ilPSP.MultidimensionalArray, ilPSP.MultidimensionalArray[], int, int, ilPSP.MultidimensionalArray, int)') |  |
| [InnerEdgeFlux(double, int, MultidimensionalArray, MultidimensionalArray, MultidimensionalArray[], MultidimensionalArray[], MultidimensionalArray[], MultidimensionalArray[], int, int, MultidimensionalArray)](INonlinearFluxEx_InnerEdgeFlux_Mc45dkSuVc6mPUKV6Rn7fA.md 'BoSSS.Foundation.INonlinearFluxEx.InnerEdgeFlux(double, int, ilPSP.MultidimensionalArray, ilPSP.MultidimensionalArray, ilPSP.MultidimensionalArray[], ilPSP.MultidimensionalArray[], ilPSP.MultidimensionalArray[], ilPSP.MultidimensionalArray[], int, int, ilPSP.MultidimensionalArray)') |  |
