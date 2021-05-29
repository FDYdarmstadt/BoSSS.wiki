#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation](BoSSS_Foundation.md 'BoSSS.Foundation')
## IParameterHandling Interface
Interface for equation components that require parameters which are based on the current state   
```csharp
public interface IParameterHandling :
BoSSS.Foundation.IEquationComponent
```

Implements [IEquationComponent](IEquationComponent.md 'BoSSS.Foundation.IEquationComponent')  

| Methods | |
| :--- | :--- |
| [MyParameterAlloc(DGField[])](IParameterHandling_MyParameterAlloc_dSGnNG8zO7B11Gc1RlkbfA.md 'BoSSS.Foundation.IParameterHandling.MyParameterAlloc(BoSSS.Foundation.DGField[])') | Factory for the allocation of storage for storing the parameters for this component<br/>(alternatively, [ParameterFactories](ISpatialOperator_ParameterFactories.md 'BoSSS.Foundation.ISpatialOperator.ParameterFactories') can be used.)<br/> |
| [MyParameterUpdate(DGField[], DGField[])](IParameterHandling_MyParameterUpdate_qOqcqvoOf8IIknEBP78qJA.md 'BoSSS.Foundation.IParameterHandling.MyParameterUpdate(BoSSS.Foundation.DGField[], BoSSS.Foundation.DGField[])') | Update of parameter fields used by this operator;<br/>(alternatively, [ParameterUpdates](ISpatialOperator_ParameterUpdates.md 'BoSSS.Foundation.ISpatialOperator.ParameterUpdates') can be used.) <br/> |
