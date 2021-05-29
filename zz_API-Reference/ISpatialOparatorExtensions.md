#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation](BoSSS_Foundation.md 'BoSSS.Foundation')
## ISpatialOparatorExtensions Class
Extension functions for [ISpatialOperator](ISpatialOperator.md 'BoSSS.Foundation.ISpatialOperator')
```csharp
public static class ISpatialOparatorExtensions
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; ISpatialOparatorExtensions  

| Methods | |
| :--- | :--- |
| [InvokeParameterFactory(ISpatialOperator, IEnumerable&lt;DGField&gt;)](ISpatialOparatorExtensions_InvokeParameterFactory_GMbslXGG8sThfIIsw0Yygg.md 'BoSSS.Foundation.ISpatialOparatorExtensions.InvokeParameterFactory(BoSSS.Foundation.ISpatialOperator, System.Collections.Generic.IEnumerable&lt;BoSSS.Foundation.DGField&gt;)') | Involves all [ParameterFactories](ISpatialOperator_ParameterFactories.md 'BoSSS.Foundation.ISpatialOperator.ParameterFactories') events <br/>and all [MyParameterAlloc(DGField[])](IParameterHandling_MyParameterAlloc_dSGnNG8zO7B11Gc1RlkbfA.md 'BoSSS.Foundation.IParameterHandling.MyParameterAlloc(BoSSS.Foundation.DGField[])') methods in the operators equation components <br/>in order to allocate operator storage.<br/> |
| [InvokeParameterUpdate(ISpatialOperator, double, DGField[], DGField[])](ISpatialOparatorExtensions_InvokeParameterUpdate_kbwUYM44VFKAcUKhjhOC8Q.md 'BoSSS.Foundation.ISpatialOparatorExtensions.InvokeParameterUpdate(BoSSS.Foundation.ISpatialOperator, double, BoSSS.Foundation.DGField[], BoSSS.Foundation.DGField[])') | Involves all [ParameterUpdates](ISpatialOperator_ParameterUpdates.md 'BoSSS.Foundation.ISpatialOperator.ParameterUpdates') events <br/>and all [MyParameterUpdate(DGField[], DGField[])](IParameterHandling_MyParameterUpdate_qOqcqvoOf8IIknEBP78qJA.md 'BoSSS.Foundation.IParameterHandling.MyParameterUpdate(BoSSS.Foundation.DGField[], BoSSS.Foundation.DGField[])') methods in the operators equation components <br/>in order to allocate operator storage.<br/> |
