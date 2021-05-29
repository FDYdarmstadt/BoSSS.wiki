#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation](BoSSS_Foundation.md 'BoSSS.Foundation')
## QuadOrderFunc Class
Provides a Function to Calculate Quadrature Orders  
```csharp
public static class QuadOrderFunc
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; QuadOrderFunc  

| Methods | |
| :--- | :--- |
| [FixedOrder(int)](QuadOrderFunc_FixedOrder_Tu6qEadbJLo_mqJB+yFN4Q.md 'BoSSS.Foundation.QuadOrderFunc.FixedOrder(int)') | A fixed quadrature order, which completely ignored the DG polynomial degrees of any DG field.<br/> |
| [Linear()](QuadOrderFunc_Linear().md 'BoSSS.Foundation.QuadOrderFunc.Linear()') | Assumes a linear integrand, resp. flux.<br/> |
| [MaxDegTimesTwo()](QuadOrderFunc_MaxDegTimesTwo().md 'BoSSS.Foundation.QuadOrderFunc.MaxDegTimesTwo()') | Twice the maximum degree of any of the domain, parameter or codomain fields.<br/> |
| [MaxOr0&lt;T&gt;(T)](QuadOrderFunc_MaxOr0_Uk4wf419n08c2zQB7hA_Zg.md 'BoSSS.Foundation.QuadOrderFunc.MaxOr0&lt;T&gt;(T)') | Returns 0 for an empty list<br/> |
| [NonLinear(int)](QuadOrderFunc_NonLinear_HP0MFHdd1YRoETBcNzbk3A.md 'BoSSS.Foundation.QuadOrderFunc.NonLinear(int)') | Assumes a non-linear integrand where the highest term behaves like<br/>\f$  u^{\texttt{NonLinDeg"}} \f$<br/> |
| [NonLinearWithoutParameters(int, bool)](QuadOrderFunc_NonLinearWithoutParameters_hTrKvoVUmsxcx30PdSz56w.md 'BoSSS.Foundation.QuadOrderFunc.NonLinearWithoutParameters(int, bool)') | Just as [NonLinear(int)](QuadOrderFunc_NonLinear_HP0MFHdd1YRoETBcNzbk3A.md 'BoSSS.Foundation.QuadOrderFunc.NonLinear(int)'), but ignoring the degree of<br/>the parameter fields.<br/> |
| [SumOfMaxDegrees(int, bool)](QuadOrderFunc_SumOfMaxDegrees_IRj_P5C+dlHkTIsFuzXiDA.md 'BoSSS.Foundation.QuadOrderFunc.SumOfMaxDegrees(int, bool)') | Version of [NonLinear(int)](QuadOrderFunc_NonLinear_HP0MFHdd1YRoETBcNzbk3A.md 'BoSSS.Foundation.QuadOrderFunc.NonLinear(int)') where rounding can be<br/>controlled<br/> |
| [SumOfMaxDegreesWithRounding(int[], int[], int[], int, bool)](QuadOrderFunc_SumOfMaxDegreesWithRounding_W8wePPQo_FFepaVbjpGPaQ.md 'BoSSS.Foundation.QuadOrderFunc.SumOfMaxDegreesWithRounding(int[], int[], int[], int, bool)') | used by [SumOfMaxDegrees(int, bool)](QuadOrderFunc_SumOfMaxDegrees_IRj_P5C+dlHkTIsFuzXiDA.md 'BoSSS.Foundation.QuadOrderFunc.SumOfMaxDegrees(int, bool)').<br/> |
