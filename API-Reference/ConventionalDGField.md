#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation](BoSSS_Foundation.md 'BoSSS.Foundation')
## ConventionalDGField Class
Base class for 'normal' DG fields ([SinglePhaseField](SinglePhaseField.md 'BoSSS.Foundation.SinglePhaseField'),  
sparse fields planned, ...), i.e. fields that have a fixed number of  
DOF per cell.  
```csharp
public abstract class ConventionalDGField : BoSSS.Foundation.DGField
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; [DGField](DGField.md 'BoSSS.Foundation.DGField') &#129106; ConventionalDGField  

Derived  
&#8627; [SinglePhaseField](SinglePhaseField.md 'BoSSS.Foundation.SinglePhaseField')  

| Constructors | |
| :--- | :--- |
| [ConventionalDGField(Basis, string)](ConventionalDGField__ctor_xLKlmfGeOJVs6pQbnayc0w.md 'BoSSS.Foundation.ConventionalDGField.ConventionalDGField(BoSSS.Foundation.Basis, string)') | ctor<br/> |

| Methods | |
| :--- | :--- |
| [CloneAs()](ConventionalDGField_CloneAs().md 'BoSSS.Foundation.ConventionalDGField.CloneAs()') | guess what?<br/> |
| [CopyFromMPIrecvBuffer(int, double[], int)](ConventionalDGField_CopyFromMPIrecvBuffer_99KMsGK+4kb6HZx9tOa31A.md 'BoSSS.Foundation.ConventionalDGField.CopyFromMPIrecvBuffer(int, double[], int)') | see [CopyFromMPIrecvBuffer(int, double[], int)](DGField_CopyFromMPIrecvBuffer_9OcNIvK_LFdAXPqwk4hJJw.md 'BoSSS.Foundation.DGField.CopyFromMPIrecvBuffer(int, double[], int)');<br/> |
| [Derivative(double, DGField, int, CellMask)](ConventionalDGField_Derivative_54ab_qXxLcAnfctvTxGKkQ.md 'BoSSS.Foundation.ConventionalDGField.Derivative(double, BoSSS.Foundation.DGField, int, BoSSS.Foundation.Grid.CellMask)') | accumulates the derivative of DG field [f](ConventionalDGField_Derivative_54ab_qXxLcAnfctvTxGKkQ.md#BoSSS_Foundation_ConventionalDGField_Derivative(double_BoSSS_Foundation_DGField_int_BoSSS_Foundation_Grid_CellMask)_f 'BoSSS.Foundation.ConventionalDGField.Derivative(double, BoSSS.Foundation.DGField, int, BoSSS.Foundation.Grid.CellMask).f') <br/>(along the [d](ConventionalDGField_Derivative_54ab_qXxLcAnfctvTxGKkQ.md#BoSSS_Foundation_ConventionalDGField_Derivative(double_BoSSS_Foundation_DGField_int_BoSSS_Foundation_Grid_CellMask)_d 'BoSSS.Foundation.ConventionalDGField.Derivative(double, BoSSS.Foundation.DGField, int, BoSSS.Foundation.Grid.CellMask).d')-th axis) times [alpha](ConventionalDGField_Derivative_54ab_qXxLcAnfctvTxGKkQ.md#BoSSS_Foundation_ConventionalDGField_Derivative(double_BoSSS_Foundation_DGField_int_BoSSS_Foundation_Grid_CellMask)_alpha 'BoSSS.Foundation.ConventionalDGField.Derivative(double, BoSSS.Foundation.DGField, int, BoSSS.Foundation.Grid.CellMask).alpha')<br/>to this field, i.e. <br /><br/>this = this + [alpha](ConventionalDGField_Derivative_54ab_qXxLcAnfctvTxGKkQ.md#BoSSS_Foundation_ConventionalDGField_Derivative(double_BoSSS_Foundation_DGField_int_BoSSS_Foundation_Grid_CellMask)_alpha 'BoSSS.Foundation.ConventionalDGField.Derivative(double, BoSSS.Foundation.DGField, int, BoSSS.Foundation.Grid.CellMask).alpha')* \f$ \frac{\partial}{\partial x_d} \f$ [f](ConventionalDGField_Derivative_54ab_qXxLcAnfctvTxGKkQ.md#BoSSS_Foundation_ConventionalDGField_Derivative(double_BoSSS_Foundation_DGField_int_BoSSS_Foundation_Grid_CellMask)_f 'BoSSS.Foundation.ConventionalDGField.Derivative(double, BoSSS.Foundation.DGField, int, BoSSS.Foundation.Grid.CellMask).f');<br/> |
| [EvaluateMean(int, int, MultidimensionalArray, int, double)](ConventionalDGField_EvaluateMean_ik_hC0g5ATpKVBbLu9bwTg.md 'BoSSS.Foundation.ConventionalDGField.EvaluateMean(int, int, ilPSP.MultidimensionalArray, int, double)') | evaluates the mean value over a cell;<br/>of course, the mean value doesn't depend on node set or anything like that,<br/>so no information about that has to be provided.<br/> |
| [FillMPISendBuffer(int, double[], int)](ConventionalDGField_FillMPISendBuffer_m80Dmlj35lPz5+6mnFwZ6g.md 'BoSSS.Foundation.ConventionalDGField.FillMPISendBuffer(int, double[], int)') | see [FillMPISendBuffer(int, double[], int)](DGField_FillMPISendBuffer_wMnR3OFDUgRTCzw8mK7Mtg.md 'BoSSS.Foundation.DGField.FillMPISendBuffer(int, double[], int)');<br/> |
| [GetMPIRecvBufferSize(int)](ConventionalDGField_GetMPIRecvBufferSize_JmfNRN+syXRgUZ25ORWSJA.md 'BoSSS.Foundation.ConventionalDGField.GetMPIRecvBufferSize(int)') | see [GetMPIRecvBufferSize(int)](DGField_GetMPIRecvBufferSize_fjEk4n+no75IE_qB7NWB2A.md 'BoSSS.Foundation.DGField.GetMPIRecvBufferSize(int)');<br/> |
| [GetMPISendBufferSize(int)](ConventionalDGField_GetMPISendBufferSize_2Gcdcws6OIJHVNSiB_O2ZA.md 'BoSSS.Foundation.ConventionalDGField.GetMPISendBufferSize(int)') | see [GetMPISendBufferSize(int)](DGField_GetMPISendBufferSize_zl1rZ69oWXvlaXai_EvUuQ.md 'BoSSS.Foundation.DGField.GetMPISendBufferSize(int)');<br/> |
| [L2Norm(CellMask)](ConventionalDGField_L2Norm_uOzDw7JNy1DQLrK_lZH3gQ.md 'BoSSS.Foundation.ConventionalDGField.L2Norm(BoSSS.Foundation.Grid.CellMask)') | computes the L2 - norm based on Parceval's equality<br/> |
| [L2NormPerMode(int, CellMask)](ConventionalDGField_L2NormPerMode__SYH_Hkv8z_IRClYvBhc8w.md 'BoSSS.Foundation.ConventionalDGField.L2NormPerMode(int, BoSSS.Foundation.Grid.CellMask)') | computes the L2 - norm based on Parceval's equality, for a specific<br/>polynomial degree [deg](ConventionalDGField_L2NormPerMode__SYH_Hkv8z_IRClYvBhc8w.md#BoSSS_Foundation_ConventionalDGField_L2NormPerMode(int_BoSSS_Foundation_Grid_CellMask)_deg 'BoSSS.Foundation.ConventionalDGField.L2NormPerMode(int, BoSSS.Foundation.Grid.CellMask).deg').<br/> |
