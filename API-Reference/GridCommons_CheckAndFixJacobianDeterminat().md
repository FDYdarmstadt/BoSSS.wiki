#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Grid.Classic](BoSSS_Foundation_Grid_Classic.md 'BoSSS.Foundation.Grid.Classic').[GridCommons](GridCommons.md 'BoSSS.Foundation.Grid.Classic.GridCommons')
## GridCommons.CheckAndFixJacobianDeterminat() Method
Checks that the Jacobian determinant of all cells is positive.  
Elements with purly negative Jacobian determinant are fixed by a mirror operation.  
If the Jacobian determinant flips sign in one cell, this is an un-recoverable error.  
```csharp
public void CheckAndFixJacobianDeterminat();
```
