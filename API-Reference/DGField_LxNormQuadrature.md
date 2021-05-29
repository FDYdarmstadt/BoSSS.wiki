#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation](BoSSS_Foundation.md 'BoSSS.Foundation').[DGField](DGField.md 'BoSSS.Foundation.DGField')
## DGField.LxNormQuadrature Class
quadrature that calculates some norm such as the L2 norm  
```csharp
private class DGField.LxNormQuadrature : BoSSS.Foundation.Quadrature.CellQuadrature
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; [BoSSS.Foundation.Quadrature.Quadrature&lt;](Quadrature_TQuadRule_TDomain_.md 'BoSSS.Foundation.Quadrature.Quadrature&lt;TQuadRule,TDomain&gt;')[QuadRule](QuadRule.md 'BoSSS.Foundation.Quadrature.QuadRule')[,](Quadrature_TQuadRule_TDomain_.md 'BoSSS.Foundation.Quadrature.Quadrature&lt;TQuadRule,TDomain&gt;')[CellMask](CellMask.md 'BoSSS.Foundation.Grid.CellMask')[&gt;](Quadrature_TQuadRule_TDomain_.md 'BoSSS.Foundation.Quadrature.Quadrature&lt;TQuadRule,TDomain&gt;') &#129106; [CellQuadrature](CellQuadrature.md 'BoSSS.Foundation.Quadrature.CellQuadrature') &#129106; LxNormQuadrature  

Derived  
&#8627; [LocalLxNormQuadrature](DGField_LocalLxNormQuadrature.md 'BoSSS.Foundation.DGField.LocalLxNormQuadrature')  

| Constructors | |
| :--- | :--- |
| [LxNormQuadrature(DGField, ScalarFunction, Func&lt;double[],double,double,double&gt;, ICompositeQuadRule&lt;QuadRule&gt;)](DGField_LxNormQuadrature__ctor_1fPyEIRLg_JhyH8N1qoxuQ.md 'BoSSS.Foundation.DGField.LxNormQuadrature.LxNormQuadrature(BoSSS.Foundation.DGField, BoSSS.Foundation.ScalarFunction, System.Func&lt;double[],double,double,double&gt;, BoSSS.Foundation.Quadrature.ICompositeQuadRule&lt;BoSSS.Foundation.Quadrature.QuadRule&gt;)') | ctor.<br/> |
| [LxNormQuadrature(DGField, ScalarFunctionEx, Func&lt;double[],double,double,double&gt;, ICompositeQuadRule&lt;QuadRule&gt;)](DGField_LxNormQuadrature__ctor_xAe4aY57R6SLNlnvkbyR6w.md 'BoSSS.Foundation.DGField.LxNormQuadrature.LxNormQuadrature(BoSSS.Foundation.DGField, BoSSS.Foundation.ScalarFunctionEx, System.Func&lt;double[],double,double,double&gt;, BoSSS.Foundation.Quadrature.ICompositeQuadRule&lt;BoSSS.Foundation.Quadrature.QuadRule&gt;)') | ctor.<br/> |

| Fields | |
| :--- | :--- |
| [m_NodesTransformed](DGField_LxNormQuadrature_m_NodesTransformed.md 'BoSSS.Foundation.DGField.LxNormQuadrature.m_NodesTransformed') | 1st index: cell index (minus some offset);<br/>2nd index: node index;<br/>3rd index; spatial coordinate;<br/> |

| Properties | |
| :--- | :--- |
| [LxNorm](DGField_LxNormQuadrature_LxNorm.md 'BoSSS.Foundation.DGField.LxNormQuadrature.LxNorm') | returns the L2 Norm to the power of 2<br/> |

| Methods | |
| :--- | :--- |
| [Evaluate(int, int, QuadRule, MultidimensionalArray)](DGField_LxNormQuadrature_Evaluate_CtS1wtRrj7SCl6fr4eJdUg.md 'BoSSS.Foundation.DGField.LxNormQuadrature.Evaluate(int, int, BoSSS.Foundation.Quadrature.QuadRule, ilPSP.MultidimensionalArray)') | Integrand evaluation.<br/> |
