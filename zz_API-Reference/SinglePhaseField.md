#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation](BoSSS_Foundation.md 'BoSSS.Foundation')
## SinglePhaseField Class
'normal' DG field  
```csharp
public class SinglePhaseField : BoSSS.Foundation.ConventionalDGField
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; [DGField](DGField.md 'BoSSS.Foundation.DGField') &#129106; [ConventionalDGField](ConventionalDGField.md 'BoSSS.Foundation.ConventionalDGField') &#129106; SinglePhaseField  

| Constructors | |
| :--- | :--- |
| [SinglePhaseField(Basis, string)](SinglePhaseField__ctor_76qMfhaL1oZHLSAY5FGAWQ.md 'BoSSS.Foundation.SinglePhaseField.SinglePhaseField(BoSSS.Foundation.Basis, string)') | constructs a new field. <br/> |
| [SinglePhaseField(Basis)](SinglePhaseField__ctor_KhXIwhyMlIT_N73+ECfUXg.md 'BoSSS.Foundation.SinglePhaseField.SinglePhaseField(BoSSS.Foundation.Basis)') | constructs a new field with an empty identification string <br/>(see [Identification](DGField_Identification.md 'BoSSS.Foundation.DGField.Identification')); Because of this, this<br/>field can't be used for IO;<br/> |

| Fields | |
| :--- | :--- |
| [m_Mda_Coordinates](SinglePhaseField_m_Mda_Coordinates.md 'BoSSS.Foundation.SinglePhaseField.m_Mda_Coordinates') | storage for DG coordinates: [Coordinates](DGField_Coordinates.md 'BoSSS.Foundation.DGField.Coordinates') |

| Properties | |
| :--- | :--- |
| [Coordinates](SinglePhaseField_Coordinates.md 'BoSSS.Foundation.SinglePhaseField.Coordinates') | DG Coordinates<br/> |
| [Initializer](SinglePhaseField_Initializer.md 'BoSSS.Foundation.SinglePhaseField.Initializer') | To support IO-architecture, NOT for direct user interaction. <br/>Note that it is essential that this member always returns the SAME object (reference-equals)!<br/> |

| Methods | |
| :--- | :--- |
| [Acc(double, DGField, CellMask)](SinglePhaseField_Acc_ETcucwf9gHHJX5PEmpS9kA.md 'BoSSS.Foundation.SinglePhaseField.Acc(double, BoSSS.Foundation.DGField, BoSSS.Foundation.Grid.CellMask)') | see [Acc(double, DGField, CellMask)](DGField_Acc_q4gv7AEsFurX4CW5a8MDng.md 'BoSSS.Foundation.DGField.Acc(double, BoSSS.Foundation.DGField, BoSSS.Foundation.Grid.CellMask)');<br/> |
| [Clone()](SinglePhaseField_Clone().md 'BoSSS.Foundation.SinglePhaseField.Clone()') | guess what?<br/> |
| [CloneAs()](SinglePhaseField_CloneAs().md 'BoSSS.Foundation.SinglePhaseField.CloneAs()') | guess what?<br/> |
| [CopyFromMPIrecvBuffer(int, double[], int)](SinglePhaseField_CopyFromMPIrecvBuffer_0OCx0nj9cBCTadN_YbYwGw.md 'BoSSS.Foundation.SinglePhaseField.CopyFromMPIrecvBuffer(int, double[], int)') | see [CopyFromMPIrecvBuffer(int, double[], int)](DGField_CopyFromMPIrecvBuffer_9OcNIvK_LFdAXPqwk4hJJw.md 'BoSSS.Foundation.DGField.CopyFromMPIrecvBuffer(int, double[], int)'), performance-optimized version;<br/> |
| [Evaluate(int, int, NodeSet, MultidimensionalArray, int, double)](SinglePhaseField_Evaluate_cMfptQlRpalydgnrr3mpQw.md 'BoSSS.Foundation.SinglePhaseField.Evaluate(int, int, BoSSS.Foundation.NodeSet, ilPSP.MultidimensionalArray, int, double)') | see [Evaluate(int, int, NodeSet, MultidimensionalArray, int, double)](DGField_Evaluate_POSdQapFQRieHm2tjKQYYA.md 'BoSSS.Foundation.DGField.Evaluate(int, int, BoSSS.Foundation.NodeSet, ilPSP.MultidimensionalArray, int, double)') |
| [EvaluateEdge(int, int, NodeSet, MultidimensionalArray, MultidimensionalArray, MultidimensionalArray, MultidimensionalArray, MultidimensionalArray, MultidimensionalArray, int, double)](SinglePhaseField_EvaluateEdge_D8oXMXKgmClAqSGEsy59Uw.md 'BoSSS.Foundation.SinglePhaseField.EvaluateEdge(int, int, BoSSS.Foundation.NodeSet, ilPSP.MultidimensionalArray, ilPSP.MultidimensionalArray, ilPSP.MultidimensionalArray, ilPSP.MultidimensionalArray, ilPSP.MultidimensionalArray, ilPSP.MultidimensionalArray, int, double)') | Evaluates the field along edges.<br/> |
| [EvaluateGradient(int, int, NodeSet, MultidimensionalArray, int, double)](SinglePhaseField_EvaluateGradient_ckLANtoF2YEn8WT2ymXbLg.md 'BoSSS.Foundation.SinglePhaseField.EvaluateGradient(int, int, BoSSS.Foundation.NodeSet, ilPSP.MultidimensionalArray, int, double)') | Evaluates the gradient of the field;<br/> |
| [EvaluateHessian(int, int, NodeSet, MultidimensionalArray)](SinglePhaseField_EvaluateHessian_nkch5NbzdX9GIIHTHsCuNw.md 'BoSSS.Foundation.SinglePhaseField.EvaluateHessian(int, int, BoSSS.Foundation.NodeSet, ilPSP.MultidimensionalArray)') | Evaluates all 2nd derivatives (by cell-local analytic derivation of<br/>the basis polynomials) of this field; <br/> |
| [Factory(Basis, string)](SinglePhaseField_Factory_itIImX3hbaSXnpp9G+STPg.md 'BoSSS.Foundation.SinglePhaseField.Factory(BoSSS.Foundation.Basis, string)') | an implementation of [FieldFactory<T>](https://docs.microsoft.com/en-us/dotnet/api/FieldFactory<T> 'FieldFactory<T>') that creates<br/>[SinglePhaseField](SinglePhaseField.md 'BoSSS.Foundation.SinglePhaseField')-DG-fields.<br/> |
| [FillMPISendBuffer(int, double[], int)](SinglePhaseField_FillMPISendBuffer_oOf7NS5FlQ38zRZ9VtXtug.md 'BoSSS.Foundation.SinglePhaseField.FillMPISendBuffer(int, double[], int)') | see [FillMPISendBuffer(int, double[], int)](DGField_FillMPISendBuffer_wMnR3OFDUgRTCzw8mK7Mtg.md 'BoSSS.Foundation.DGField.FillMPISendBuffer(int, double[], int)'), performance-optimized version;<br/> |
