#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation](BoSSS_Foundation.md 'BoSSS.Foundation').[DGField](DGField.md 'BoSSS.Foundation.DGField')
## DGField.DerivativeFlux Class
A flux to compute du/dx, used by [DerivativeByFlux(double, DGField, int, SubGrid, SubGridBoundaryModes)](DGField_DerivativeByFlux_eZe51zEEWLb2c6wGDTQ2zw.md 'BoSSS.Foundation.DGField.DerivativeByFlux(double, BoSSS.Foundation.DGField, int, BoSSS.Foundation.Grid.SubGrid, BoSSS.Foundation.SubGridBoundaryModes)');  
```csharp
protected class DGField.DerivativeFlux :
BoSSS.Foundation.INonlinearFlux,
BoSSS.Foundation.IEquationComponent
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; DerivativeFlux  

Implements [INonlinearFlux](INonlinearFlux.md 'BoSSS.Foundation.INonlinearFlux'), [IEquationComponent](IEquationComponent.md 'BoSSS.Foundation.IEquationComponent')  

| Constructors | |
| :--- | :--- |
| [DerivativeFlux(int)](DGField_DerivativeFlux__ctor_quUcx1C6RE5utFIShwmxAg.md 'BoSSS.Foundation.DGField.DerivativeFlux.DerivativeFlux(int)') |  |

| Fields | |
| :--- | :--- |
| [m_d](DGField_DerivativeFlux_m_d.md 'BoSSS.Foundation.DGField.DerivativeFlux.m_d') | spatial direction of the derivation: 0 for derivation in<br/>x-direction, 1 for y-direction, ...<br/> |

| Properties | |
| :--- | :--- |
| [ArgumentOrdering](DGField_DerivativeFlux_ArgumentOrdering.md 'BoSSS.Foundation.DGField.DerivativeFlux.ArgumentOrdering') | see [ArgumentOrdering](IEquationComponent_ArgumentOrdering.md 'BoSSS.Foundation.IEquationComponent.ArgumentOrdering') |
| [ParameterOrdering](DGField_DerivativeFlux_ParameterOrdering.md 'BoSSS.Foundation.DGField.DerivativeFlux.ParameterOrdering') | see [ParameterOrdering](IEquationComponent_ParameterOrdering.md 'BoSSS.Foundation.IEquationComponent.ParameterOrdering') |

| Methods | |
| :--- | :--- |
| [BorderEdgeFlux(double, int, MultidimensionalArray, MultidimensionalArray, bool, byte[], int, MultidimensionalArray[], int, int, MultidimensionalArray)](DGField_DerivativeFlux_BorderEdgeFlux_mNwpyhFfGg8A5iTlBEq_0w.md 'BoSSS.Foundation.DGField.DerivativeFlux.BorderEdgeFlux(double, int, ilPSP.MultidimensionalArray, ilPSP.MultidimensionalArray, bool, byte[], int, ilPSP.MultidimensionalArray[], int, int, ilPSP.MultidimensionalArray)') | see [BorderEdgeFlux(double, int, MultidimensionalArray, MultidimensionalArray, bool, byte[], int, MultidimensionalArray[], int, int, MultidimensionalArray)](INonlinearFlux_BorderEdgeFlux_Pv9VKciNMmV_NWfaZpzZFw.md 'BoSSS.Foundation.INonlinearFlux.BorderEdgeFlux(double, int, ilPSP.MultidimensionalArray, ilPSP.MultidimensionalArray, bool, byte[], int, ilPSP.MultidimensionalArray[], int, int, ilPSP.MultidimensionalArray)') |
| [Flux(double, MultidimensionalArray, MultidimensionalArray[], int, int, MultidimensionalArray)](DGField_DerivativeFlux_Flux_ug7BxFOKa6VkG7KdnRsjhw.md 'BoSSS.Foundation.DGField.DerivativeFlux.Flux(double, ilPSP.MultidimensionalArray, ilPSP.MultidimensionalArray[], int, int, ilPSP.MultidimensionalArray)') | see [Flux(double, MultidimensionalArray, MultidimensionalArray[], int, int, MultidimensionalArray)](INonlinearFlux_Flux_PD5mwsu9tuAeu7W8kntmvQ.md 'BoSSS.Foundation.INonlinearFlux.Flux(double, ilPSP.MultidimensionalArray, ilPSP.MultidimensionalArray[], int, int, ilPSP.MultidimensionalArray)') |
| [InnerEdgeFlux(double, int, MultidimensionalArray, MultidimensionalArray, MultidimensionalArray[], MultidimensionalArray[], int, int, MultidimensionalArray)](DGField_DerivativeFlux_InnerEdgeFlux_zxFBc89cCtCqbAo4jQgUGg.md 'BoSSS.Foundation.DGField.DerivativeFlux.InnerEdgeFlux(double, int, ilPSP.MultidimensionalArray, ilPSP.MultidimensionalArray, ilPSP.MultidimensionalArray[], ilPSP.MultidimensionalArray[], int, int, ilPSP.MultidimensionalArray)') | A central-difference flux for computing the<br/>[m_d](DGField_DerivativeFlux_m_d.md 'BoSSS.Foundation.DGField.DerivativeFlux.m_d')-th derivative;<br /><br/>see [InnerEdgeFlux(double, int, MultidimensionalArray, MultidimensionalArray, MultidimensionalArray[], MultidimensionalArray[], int, int, MultidimensionalArray)](INonlinearFlux_InnerEdgeFlux_1qFJDfqjtFS_IqqmfRkmDw.md 'BoSSS.Foundation.INonlinearFlux.InnerEdgeFlux(double, int, ilPSP.MultidimensionalArray, ilPSP.MultidimensionalArray, ilPSP.MultidimensionalArray[], ilPSP.MultidimensionalArray[], int, int, ilPSP.MultidimensionalArray)') |
