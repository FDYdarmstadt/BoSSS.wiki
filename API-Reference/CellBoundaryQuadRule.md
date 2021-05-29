#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Quadrature](BoSSS_Foundation_Quadrature.md 'BoSSS.Foundation.Quadrature')
## CellBoundaryQuadRule Class
Variant of [QuadRule](QuadRule.md 'BoSSS.Foundation.Quadrature.QuadRule') that additionally stores the  
number of nodes per edge of the edge rules that have been used to  
construct this rule.  
```csharp
public class CellBoundaryQuadRule : BoSSS.Foundation.Quadrature.QuadRule
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; [QuadRule](QuadRule.md 'BoSSS.Foundation.Quadrature.QuadRule') &#129106; CellBoundaryQuadRule  

| Properties | |
| :--- | :--- |
| [NumbersOfNodesPerFace](CellBoundaryQuadRule_NumbersOfNodesPerFace.md 'BoSSS.Foundation.Quadrature.CellBoundaryQuadRule.NumbersOfNodesPerFace') | For each face of the reference element: The number of nodes<br/>of the edge rules that has been used to construct this volume rule.<br/> |

| Methods | |
| :--- | :--- |
| [Clone()](CellBoundaryQuadRule_Clone().md 'BoSSS.Foundation.Quadrature.CellBoundaryQuadRule.Clone()') | Creates a deep copy of this object<br/> |
| [CreateEmpty(RefElement, int, int, int)](CellBoundaryQuadRule_CreateEmpty_rRLOvHUnM26gk6etFiYJRQ.md 'BoSSS.Foundation.Quadrature.CellBoundaryQuadRule.CreateEmpty(BoSSS.Foundation.Grid.RefElements.RefElement, int, int, int)') | Creates an empty rule.<br/> |
