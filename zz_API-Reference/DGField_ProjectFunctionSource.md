#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation](BoSSS_Foundation.md 'BoSSS.Foundation').[DGField](DGField.md 'BoSSS.Foundation.DGField')
## DGField.ProjectFunctionSource Class
used by [ProjectFunction(double, Func&lt;Vector,double[],int,double&gt;, CellQuadratureScheme, DGField[])](DGField_ProjectFunction_2ycr5ek42TmOPyR2TNOAnQ.md 'BoSSS.Foundation.DGField.ProjectFunction(double, System.Func&lt;ilPSP.Vector,double[],int,double&gt;, BoSSS.Foundation.Quadrature.CellQuadratureScheme, BoSSS.Foundation.DGField[])')
```csharp
private class DGField.ProjectFunctionSource :
BoSSS.Foundation.INonlinearSource,
BoSSS.Foundation.IEquationComponent
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; ProjectFunctionSource  

Implements [INonlinearSource](INonlinearSource.md 'BoSSS.Foundation.INonlinearSource'), [IEquationComponent](IEquationComponent.md 'BoSSS.Foundation.IEquationComponent')  

| Constructors | |
| :--- | :--- |
| [ProjectFunctionSource(string[], Func&lt;Vector,double[],int,double&gt;)](DGField_ProjectFunctionSource__ctor_UE4ro0ZNOhYPuxRIXhlvsQ.md 'BoSSS.Foundation.DGField.ProjectFunctionSource.ProjectFunctionSource(string[], System.Func&lt;ilPSP.Vector,double[],int,double&gt;)') | Constructs a new source<br/> |

| Fields | |
| :--- | :--- |
| [Dom](DGField_ProjectFunctionSource_Dom.md 'BoSSS.Foundation.DGField.ProjectFunctionSource.Dom') | Domain variables<br/> |
| [m_f](DGField_ProjectFunctionSource_m_f.md 'BoSSS.Foundation.DGField.ProjectFunctionSource.m_f') | The function to be applied.<br/> |

| Properties | |
| :--- | :--- |
| [ArgumentOrdering](DGField_ProjectFunctionSource_ArgumentOrdering.md 'BoSSS.Foundation.DGField.ProjectFunctionSource.ArgumentOrdering') | The domain variables, see<br/>[ProjectFunctionSource(string[], Func&lt;Vector,double[],int,double&gt;)](DGField_ProjectFunctionSource__ctor_UE4ro0ZNOhYPuxRIXhlvsQ.md 'BoSSS.Foundation.DGField.ProjectFunctionSource.ProjectFunctionSource(string[], System.Func&lt;ilPSP.Vector,double[],int,double&gt;)') |
| [ParameterOrdering](DGField_ProjectFunctionSource_ParameterOrdering.md 'BoSSS.Foundation.DGField.ProjectFunctionSource.ParameterOrdering') | Empty<br/> |

| Methods | |
| :--- | :--- |
| [Source(double, MultidimensionalArray, MultidimensionalArray[], int, int, int, MultidimensionalArray)](DGField_ProjectFunctionSource_Source_C4YOGjfbsnb1o1NL+u2bqg.md 'BoSSS.Foundation.DGField.ProjectFunctionSource.Source(double, ilPSP.MultidimensionalArray, ilPSP.MultidimensionalArray[], int, int, int, ilPSP.MultidimensionalArray)') | Applies the given in each evaluation point.<br/> |
