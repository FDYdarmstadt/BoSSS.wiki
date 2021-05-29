#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation](BoSSS_Foundation.md 'BoSSS.Foundation')
## CoefficientSet Class
Set of various custom resp. predefined coefficients,   
```csharp
public class CoefficientSet
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; CoefficientSet  
### Remarks
By encapsulation of the arguments of [CoefficientUpdate(CoefficientSet, int[], int)](IEquationComponentCoefficient_CoefficientUpdate_5iMBkzShbcV_F+cN0dBKvQ.md 'BoSSS.Foundation.IEquationComponentCoefficient.CoefficientUpdate(BoSSS.Foundation.CoefficientSet, int[], int)') in a separate  
class it is easy tho change/add variables without updating each and every interface implementation.  

| Fields | |
| :--- | :--- |
| [CellLengthScales](CoefficientSet_CellLengthScales.md 'BoSSS.Foundation.CoefficientSet.CellLengthScales') | length scales for cells (e.g. for computing penalty parameters or local CFL numbers),<br/>typically (in the DG case) the values from [CellLengthScale](GridData_CellData_CellLengthScale.md 'BoSSS.Foundation.Grid.Classic.GridData.CellData.CellLengthScale') |
| [EdgeLengthScales](CoefficientSet_EdgeLengthScales.md 'BoSSS.Foundation.CoefficientSet.EdgeLengthScales') | length scales for edges (e.g. for computing penalty parameters)<br/>typically (in the DG case) the values from [h_min_Edge](GridData_EdgeData_h_min_Edge.md 'BoSSS.Foundation.Grid.Classic.GridData.EdgeData.h_min_Edge') |
| [GrdDat](CoefficientSet_GrdDat.md 'BoSSS.Foundation.CoefficientSet.GrdDat') | Reference to grid<br/> |
| [HomotopyValue](CoefficientSet_HomotopyValue.md 'BoSSS.Foundation.CoefficientSet.HomotopyValue') | scalar on the homotopy path a nonlinear solver<br/> |
| [SpeciesSubGrdMask](CoefficientSet_SpeciesSubGrdMask.md 'BoSSS.Foundation.CoefficientSet.SpeciesSubGrdMask') | Species Subgrid<br/> |
| [UserDefinedValues](CoefficientSet_UserDefinedValues.md 'BoSSS.Foundation.CoefficientSet.UserDefinedValues') | collection of user-defined objects<br/> |
