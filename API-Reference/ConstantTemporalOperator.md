#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation](BoSSS_Foundation.md 'BoSSS.Foundation')
## ConstantTemporalOperator Class
A constant, diagonal operator  
```csharp
public class ConstantTemporalOperator :
BoSSS.Foundation.ITemporalOperator
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; ConstantTemporalOperator  

Implements [ITemporalOperator](ITemporalOperator.md 'BoSSS.Foundation.ITemporalOperator')  

| Constructors | |
| :--- | :--- |
| [ConstantTemporalOperator(SpatialOperator, double)](ConstantTemporalOperator__ctor_DCqNGc8nltNS39sHdznbGQ.md 'BoSSS.Foundation.ConstantTemporalOperator.ConstantTemporalOperator(BoSSS.Foundation.SpatialOperator, double)') | Ctor, the same factor in the temporal derivative for all <br/> |
| [ConstantTemporalOperator(SpatialOperator, double[])](ConstantTemporalOperator__ctor_yYrGVrqpoZ4eE935sjSIjw.md 'BoSSS.Foundation.ConstantTemporalOperator.ConstantTemporalOperator(BoSSS.Foundation.SpatialOperator, double[])') | Ctor<br/> |

| Methods | |
| :--- | :--- |
| [Commit()](ConstantTemporalOperator_Commit().md 'BoSSS.Foundation.ConstantTemporalOperator.Commit()') | locks the configuration of the operator<br/> |
| [GetMassMatrixBuilder(UnsetteledCoordinateMapping, IList&lt;DGField&gt;, UnsetteledCoordinateMapping)](ConstantTemporalOperator_GetMassMatrixBuilder_hHrFGJZJw24MWNfYLjl5Og.md 'BoSSS.Foundation.ConstantTemporalOperator.GetMassMatrixBuilder(BoSSS.Foundation.UnsetteledCoordinateMapping, System.Collections.Generic.IList&lt;BoSSS.Foundation.DGField&gt;, BoSSS.Foundation.UnsetteledCoordinateMapping)') | Returns an matrix builder which always accumulates the same diagonal matrix.<br/> |
| [SetDiagonal(int, double)](ConstantTemporalOperator_SetDiagonal_prnAngv2u4cIXdIuX1CNkg.md 'BoSSS.Foundation.ConstantTemporalOperator.SetDiagonal(int, double)') | Modifies the diagonal entries.<br/> |
| [SetDiagonal(string, double)](ConstantTemporalOperator_SetDiagonal_jBprViQ3+HN2Uq3BFm75Yw.md 'BoSSS.Foundation.ConstantTemporalOperator.SetDiagonal(string, double)') | Modifies the diagonal entries.<br/> |
