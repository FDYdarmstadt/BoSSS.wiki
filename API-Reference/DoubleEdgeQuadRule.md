#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Quadrature](BoSSS_Foundation_Quadrature.md 'BoSSS.Foundation.Quadrature')
## DoubleEdgeQuadRule Class
Variant of [QuadRule](QuadRule.md 'BoSSS.Foundation.Quadrature.QuadRule') for edge integrals,   
where different nodes/weights can be used for both sides  
```csharp
public class DoubleEdgeQuadRule : BoSSS.Foundation.Quadrature.QuadRule
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; [QuadRule](QuadRule.md 'BoSSS.Foundation.Quadrature.QuadRule') &#129106; DoubleEdgeQuadRule  

| Fields | |
| :--- | :--- |
| [Median](DoubleEdgeQuadRule_Median.md 'BoSSS.Foundation.Quadrature.DoubleEdgeQuadRule.Median') | nodes/weights from index 0 to [Median](DoubleEdgeQuadRule_Median.md 'BoSSS.Foundation.Quadrature.DoubleEdgeQuadRule.Median')-1 regard the in-cell,<br/>indices from [Median](DoubleEdgeQuadRule_Median.md 'BoSSS.Foundation.Quadrature.DoubleEdgeQuadRule.Median') to [NoOfNodes](QuadRule_NoOfNodes.md 'BoSSS.Foundation.Quadrature.QuadRule.NoOfNodes')-1 regard the out cell.<br/> |

| Methods | |
| :--- | :--- |
| [Clone()](DoubleEdgeQuadRule_Clone().md 'BoSSS.Foundation.Quadrature.DoubleEdgeQuadRule.Clone()') | Creates a deep copy of this object<br/> |
| [CreateEmpty(RefElement, int, int)](DoubleEdgeQuadRule_CreateEmpty_CrVjiIgJXk7pSqBMms0c5Q.md 'BoSSS.Foundation.Quadrature.DoubleEdgeQuadRule.CreateEmpty(BoSSS.Foundation.Grid.RefElements.RefElement, int, int)') | Creates an empty rule.<br/> |
