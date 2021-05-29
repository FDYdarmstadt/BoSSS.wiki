#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation](BoSSS_Foundation.md 'BoSSS.Foundation').[DGField](DGField.md 'BoSSS.Foundation.DGField')
## DGField.ProjectionQuadrature Class
projects a scalar function onto the DG-space;  
It's used by  
[ProjectField(double, ScalarFunction, CellQuadratureScheme)](DGField_ProjectField_h4uw9vsipugwiUgRt0OcJQ.md 'BoSSS.Foundation.DGField.ProjectField(double, BoSSS.Foundation.ScalarFunction, BoSSS.Foundation.Quadrature.CellQuadratureScheme)').  
```csharp
protected class DGField.ProjectionQuadrature : BoSSS.Foundation.Quadrature.CellQuadrature
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; [BoSSS.Foundation.Quadrature.Quadrature&lt;](Quadrature_TQuadRule_TDomain_.md 'BoSSS.Foundation.Quadrature.Quadrature&lt;TQuadRule,TDomain&gt;')[QuadRule](QuadRule.md 'BoSSS.Foundation.Quadrature.QuadRule')[,](Quadrature_TQuadRule_TDomain_.md 'BoSSS.Foundation.Quadrature.Quadrature&lt;TQuadRule,TDomain&gt;')[CellMask](CellMask.md 'BoSSS.Foundation.Grid.CellMask')[&gt;](Quadrature_TQuadRule_TDomain_.md 'BoSSS.Foundation.Quadrature.Quadrature&lt;TQuadRule,TDomain&gt;') &#129106; [CellQuadrature](CellQuadrature.md 'BoSSS.Foundation.Quadrature.CellQuadrature') &#129106; ProjectionQuadrature  

| Constructors | |
| :--- | :--- |
| [ProjectionQuadrature(DGField, double, ScalarFunction, ICompositeQuadRule&lt;QuadRule&gt;)](DGField_ProjectionQuadrature__ctor_1zc+zvmxoZv4LG1r6pDvtA.md 'BoSSS.Foundation.DGField.ProjectionQuadrature.ProjectionQuadrature(BoSSS.Foundation.DGField, double, BoSSS.Foundation.ScalarFunction, BoSSS.Foundation.Quadrature.ICompositeQuadRule&lt;BoSSS.Foundation.Quadrature.QuadRule&gt;)') |  |
| [ProjectionQuadrature(DGField, double, ScalarFunctionEx, ICompositeQuadRule&lt;QuadRule&gt;)](DGField_ProjectionQuadrature__ctor_lzNYHYSYyMbXh4jrG8Lsqg.md 'BoSSS.Foundation.DGField.ProjectionQuadrature.ProjectionQuadrature(BoSSS.Foundation.DGField, double, BoSSS.Foundation.ScalarFunctionEx, BoSSS.Foundation.Quadrature.ICompositeQuadRule&lt;BoSSS.Foundation.Quadrature.QuadRule&gt;)') |  |

| Fields | |
| :--- | :--- |
| [m_alpha](DGField_ProjectionQuadrature_m_alpha.md 'BoSSS.Foundation.DGField.ProjectionQuadrature.m_alpha') | a constant to multiply [m_func](DGField_ProjectionQuadrature_m_func.md 'BoSSS.Foundation.DGField.ProjectionQuadrature.m_func') or [m_func2](DGField_ProjectionQuadrature_m_func2.md 'BoSSS.Foundation.DGField.ProjectionQuadrature.m_func2') with;<br/> |
| [m_func](DGField_ProjectionQuadrature_m_func.md 'BoSSS.Foundation.DGField.ProjectionQuadrature.m_func') | the function to project onto [m_Owner](DGField_ProjectionQuadrature_m_Owner.md 'BoSSS.Foundation.DGField.ProjectionQuadrature.m_Owner') |
| [m_func2](DGField_ProjectionQuadrature_m_func2.md 'BoSSS.Foundation.DGField.ProjectionQuadrature.m_func2') | the function to project onto [m_Owner](DGField_ProjectionQuadrature_m_Owner.md 'BoSSS.Foundation.DGField.ProjectionQuadrature.m_Owner') |
| [m_FunctionValues](DGField_ProjectionQuadrature_m_FunctionValues.md 'BoSSS.Foundation.DGField.ProjectionQuadrature.m_FunctionValues') | results of function evaluation<br/>1st index: cell index (minus some offset);<br/>2nd index: node index;<br/> |
| [m_NodesTransformed](DGField_ProjectionQuadrature_m_NodesTransformed.md 'BoSSS.Foundation.DGField.ProjectionQuadrature.m_NodesTransformed') | 1st index: cell index (minus some offset);<br/>2nd index: node index;<br/>3rd index; spatial coordinate;<br/> |
| [m_Owner](DGField_ProjectionQuadrature_m_Owner.md 'BoSSS.Foundation.DGField.ProjectionQuadrature.m_Owner') |  |

| Methods | |
| :--- | :--- |
| [AllocateBuffers(int, NodeSet)](DGField_ProjectionQuadrature_AllocateBuffers_iJ2xQMITY2ZP8G00XO4_pA.md 'BoSSS.Foundation.DGField.ProjectionQuadrature.AllocateBuffers(int, BoSSS.Foundation.NodeSet)') | Allocates memory for the global coordinates and the function values<br/> |
| [Evaluate(int, int, QuadRule, MultidimensionalArray)](DGField_ProjectionQuadrature_Evaluate_F2yLM7aXCoss93CGN5VrOw.md 'BoSSS.Foundation.DGField.ProjectionQuadrature.Evaluate(int, int, BoSSS.Foundation.Quadrature.QuadRule, ilPSP.MultidimensionalArray)') | Integrand evaluation.<br/> |
| [SaveIntegrationResults(int, int, MultidimensionalArray)](DGField_ProjectionQuadrature_SaveIntegrationResults_bfnhVW0UIjICSpoP3IfLNw.md 'BoSSS.Foundation.DGField.ProjectionQuadrature.SaveIntegrationResults(int, int, ilPSP.MultidimensionalArray)') | performs the accumulation (multiplication of<br/>integration result by [m_alpha](DGField_ProjectionQuadrature_m_alpha.md 'BoSSS.Foundation.DGField.ProjectionQuadrature.m_alpha') and addition to)<br/>the DG coordinates of [m_Owner](DGField_ProjectionQuadrature_m_Owner.md 'BoSSS.Foundation.DGField.ProjectionQuadrature.m_Owner');<br/> |
