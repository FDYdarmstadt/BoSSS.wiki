#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Grid.RefElements](BoSSS_Foundation_Grid_RefElements.md 'BoSSS.Foundation.Grid.RefElements').[RefElement](RefElement.md 'BoSSS.Foundation.Grid.RefElements.RefElement')
## RefElement.SelectNodalPolynomials(int, NodeSet, PolynomialList, int[], int[], MultidimensionalArray, MultidimensionalArray, Func&lt;Polynomial,bool&gt;, int[]) Method
Creates a node-set and a corresponding set of nodal polynomials;  
```csharp
public void SelectNodalPolynomials(int px, out BoSSS.Foundation.NodeSet Nodes, out BoSSS.Foundation.Grid.PolynomialList _NodalBasis, out int[] Type, out int[] EntityIndex, out ilPSP.MultidimensionalArray Nodal2Modal, out ilPSP.MultidimensionalArray Modal2Nodal, System.Func<BoSSS.Foundation.Grid.Polynomial,bool> ModalBasisSelector=null, int[] NodeTypeFilter=null);
```
#### Parameters
<a name='BoSSS_Foundation_Grid_RefElements_RefElement_SelectNodalPolynomials(int_BoSSS_Foundation_NodeSet_BoSSS_Foundation_Grid_PolynomialList_int___int___ilPSP_MultidimensionalArray_ilPSP_MultidimensionalArray_System_Func_BoSSS_Foundation_Grid_Polynomial_bool__int__)_px'></a>
`px` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
<a name='BoSSS_Foundation_Grid_RefElements_RefElement_SelectNodalPolynomials(int_BoSSS_Foundation_NodeSet_BoSSS_Foundation_Grid_PolynomialList_int___int___ilPSP_MultidimensionalArray_ilPSP_MultidimensionalArray_System_Func_BoSSS_Foundation_Grid_Polynomial_bool__int__)_Nodes'></a>
`Nodes` [NodeSet](NodeSet.md 'BoSSS.Foundation.NodeSet')  
  
<a name='BoSSS_Foundation_Grid_RefElements_RefElement_SelectNodalPolynomials(int_BoSSS_Foundation_NodeSet_BoSSS_Foundation_Grid_PolynomialList_int___int___ilPSP_MultidimensionalArray_ilPSP_MultidimensionalArray_System_Func_BoSSS_Foundation_Grid_Polynomial_bool__int__)__NodalBasis'></a>
`_NodalBasis` [PolynomialList](PolynomialList.md 'BoSSS.Foundation.Grid.PolynomialList')  
  
<a name='BoSSS_Foundation_Grid_RefElements_RefElement_SelectNodalPolynomials(int_BoSSS_Foundation_NodeSet_BoSSS_Foundation_Grid_PolynomialList_int___int___ilPSP_MultidimensionalArray_ilPSP_MultidimensionalArray_System_Func_BoSSS_Foundation_Grid_Polynomial_bool__int__)_Type'></a>
`Type` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
  
<a name='BoSSS_Foundation_Grid_RefElements_RefElement_SelectNodalPolynomials(int_BoSSS_Foundation_NodeSet_BoSSS_Foundation_Grid_PolynomialList_int___int___ilPSP_MultidimensionalArray_ilPSP_MultidimensionalArray_System_Func_BoSSS_Foundation_Grid_Polynomial_bool__int__)_EntityIndex'></a>
`EntityIndex` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
  
<a name='BoSSS_Foundation_Grid_RefElements_RefElement_SelectNodalPolynomials(int_BoSSS_Foundation_NodeSet_BoSSS_Foundation_Grid_PolynomialList_int___int___ilPSP_MultidimensionalArray_ilPSP_MultidimensionalArray_System_Func_BoSSS_Foundation_Grid_Polynomial_bool__int__)_Nodal2Modal'></a>
`Nodal2Modal` [ilPSP.MultidimensionalArray](https://docs.microsoft.com/en-us/dotnet/api/ilPSP.MultidimensionalArray 'ilPSP.MultidimensionalArray')  
  
<a name='BoSSS_Foundation_Grid_RefElements_RefElement_SelectNodalPolynomials(int_BoSSS_Foundation_NodeSet_BoSSS_Foundation_Grid_PolynomialList_int___int___ilPSP_MultidimensionalArray_ilPSP_MultidimensionalArray_System_Func_BoSSS_Foundation_Grid_Polynomial_bool__int__)_Modal2Nodal'></a>
`Modal2Nodal` [ilPSP.MultidimensionalArray](https://docs.microsoft.com/en-us/dotnet/api/ilPSP.MultidimensionalArray 'ilPSP.MultidimensionalArray')  
  
<a name='BoSSS_Foundation_Grid_RefElements_RefElement_SelectNodalPolynomials(int_BoSSS_Foundation_NodeSet_BoSSS_Foundation_Grid_PolynomialList_int___int___ilPSP_MultidimensionalArray_ilPSP_MultidimensionalArray_System_Func_BoSSS_Foundation_Grid_Polynomial_bool__int__)_ModalBasisSelector'></a>
`ModalBasisSelector` [System.Func&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')[Polynomial](Polynomial.md 'BoSSS.Foundation.Grid.Polynomial')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')  
  
<a name='BoSSS_Foundation_Grid_RefElements_RefElement_SelectNodalPolynomials(int_BoSSS_Foundation_NodeSet_BoSSS_Foundation_Grid_PolynomialList_int___int___ilPSP_MultidimensionalArray_ilPSP_MultidimensionalArray_System_Func_BoSSS_Foundation_Grid_Polynomial_bool__int__)_NodeTypeFilter'></a>
`NodeTypeFilter` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
  
