#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation](BoSSS_Foundation.md 'BoSSS.Foundation')
## ConstrainedDGField Class
continuous DG field via L2-projection with continuity constraints  
```csharp
public class ConstrainedDGField
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; ConstrainedDGField  

| Constructors | |
| :--- | :--- |
| [ConstrainedDGField(Basis)](ConstrainedDGField__ctor_qSvmBgs7MO69aa0Il3455Q.md 'BoSSS.Foundation.ConstrainedDGField.ConstrainedDGField(BoSSS.Foundation.Basis)') | ctor<br/> |

| Properties | |
| :--- | :--- |
| [OpSolver](ConstrainedDGField_OpSolver.md 'BoSSS.Foundation.ConstrainedDGField.OpSolver') | linear solver for the quadratic optimization problem, matrix A has to be defined! <br/> |

| Methods | |
| :--- | :--- |
| [AccToDGField(double, ConventionalDGField, CellMask)](ConstrainedDGField_AccToDGField_AjM0l1Qd3NdtYUJsobnErA.md 'BoSSS.Foundation.ConstrainedDGField.AccToDGField(double, BoSSS.Foundation.ConventionalDGField, BoSSS.Foundation.Grid.CellMask)') | Accumulate this field to a DG Field<br/> |
| [getEdgeInterpolationNodes(int, int, int[])](ConstrainedDGField_getEdgeInterpolationNodes_mEZm0dKM_J3tEjOYc5wS7w.md 'BoSSS.Foundation.ConstrainedDGField.getEdgeInterpolationNodes(int, int, int[])') |  |
| [NegotiateNumVCond(int, MultidimensionalArray, List&lt;int&gt;)](ConstrainedDGField_NegotiateNumVCond_piKsiw_EVPhnawc+BtkbEw.md 'BoSSS.Foundation.ConstrainedDGField.NegotiateNumVCond(int, ilPSP.MultidimensionalArray, System.Collections.Generic.List&lt;int&gt;)') |  |
| [ProjectDGField(ConventionalDGField, CellMask)](ConstrainedDGField_ProjectDGField_iXKAEtNRK7+ulUBS5zfdiw.md 'BoSSS.Foundation.ConstrainedDGField.ProjectDGField(BoSSS.Foundation.ConventionalDGField, BoSSS.Foundation.Grid.CellMask)') | Projects some DG field [DGField](ConstrainedDGField_ProjectDGField_iXKAEtNRK7+ulUBS5zfdiw.md#BoSSS_Foundation_ConstrainedDGField_ProjectDGField(BoSSS_Foundation_ConventionalDGField_BoSSS_Foundation_Grid_CellMask)_DGField 'BoSSS.Foundation.ConstrainedDGField.ProjectDGField(BoSSS.Foundation.ConventionalDGField, BoSSS.Foundation.Grid.CellMask).DGField') onto the internal, continuous representation<br/> |
| [ProjectDGField2(ConventionalDGField, CellMask)](ConstrainedDGField_ProjectDGField2_ZC5U4kJM3jgiH+iRBVot2A.md 'BoSSS.Foundation.ConstrainedDGField.ProjectDGField2(BoSSS.Foundation.ConventionalDGField, BoSSS.Foundation.Grid.CellMask)') | Projects some DG field [DGField](ConstrainedDGField_ProjectDGField2_ZC5U4kJM3jgiH+iRBVot2A.md#BoSSS_Foundation_ConstrainedDGField_ProjectDGField2(BoSSS_Foundation_ConventionalDGField_BoSSS_Foundation_Grid_CellMask)_DGField 'BoSSS.Foundation.ConstrainedDGField.ProjectDGField2(BoSSS.Foundation.ConventionalDGField, BoSSS.Foundation.Grid.CellMask).DGField') onto the internal, continuous representation<br/> |
