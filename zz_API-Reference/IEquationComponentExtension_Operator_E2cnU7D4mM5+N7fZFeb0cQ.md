#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation](BoSSS_Foundation.md 'BoSSS.Foundation').[IEquationComponentExtension](IEquationComponentExtension.md 'BoSSS.Foundation.IEquationComponentExtension')
## IEquationComponentExtension.Operator(IEquationComponent, int, Func&lt;IGridData,EdgeQuadratureScheme&gt;, Func&lt;IGridData,CellQuadratureScheme&gt;) Method
creates the spatial operator that consists only of component [c](IEquationComponentExtension_Operator_E2cnU7D4mM5+N7fZFeb0cQ.md#BoSSS_Foundation_IEquationComponentExtension_Operator(BoSSS_Foundation_IEquationComponent_int_System_Func_BoSSS_Foundation_Grid_IGridData_BoSSS_Foundation_Quadrature_EdgeQuadratureScheme__System_Func_BoSSS_Foundation_Grid_IGridData_BoSSS_Foundation_Quadrature_CellQuadratureScheme_)_c 'BoSSS.Foundation.IEquationComponentExtension.Operator(BoSSS.Foundation.IEquationComponent, int, System.Func&lt;BoSSS.Foundation.Grid.IGridData,BoSSS.Foundation.Quadrature.EdgeQuadratureScheme&gt;, System.Func&lt;BoSSS.Foundation.Grid.IGridData,BoSSS.Foundation.Quadrature.CellQuadratureScheme&gt;).c')
```csharp
public static BoSSS.Foundation.SpatialOperator Operator(this BoSSS.Foundation.IEquationComponent c, int DegreeOfNonlinearity=1, System.Func<BoSSS.Foundation.Grid.IGridData,BoSSS.Foundation.Quadrature.EdgeQuadratureScheme> edgeSchemeProvider=null, System.Func<BoSSS.Foundation.Grid.IGridData,BoSSS.Foundation.Quadrature.CellQuadratureScheme> cellSchemeProvider=null);
```
#### Parameters
<a name='BoSSS_Foundation_IEquationComponentExtension_Operator(BoSSS_Foundation_IEquationComponent_int_System_Func_BoSSS_Foundation_Grid_IGridData_BoSSS_Foundation_Quadrature_EdgeQuadratureScheme__System_Func_BoSSS_Foundation_Grid_IGridData_BoSSS_Foundation_Quadrature_CellQuadratureScheme_)_c'></a>
`c` [IEquationComponent](IEquationComponent.md 'BoSSS.Foundation.IEquationComponent')  
  
<a name='BoSSS_Foundation_IEquationComponentExtension_Operator(BoSSS_Foundation_IEquationComponent_int_System_Func_BoSSS_Foundation_Grid_IGridData_BoSSS_Foundation_Quadrature_EdgeQuadratureScheme__System_Func_BoSSS_Foundation_Grid_IGridData_BoSSS_Foundation_Quadrature_CellQuadratureScheme_)_DegreeOfNonlinearity'></a>
`DegreeOfNonlinearity` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
<a name='BoSSS_Foundation_IEquationComponentExtension_Operator(BoSSS_Foundation_IEquationComponent_int_System_Func_BoSSS_Foundation_Grid_IGridData_BoSSS_Foundation_Quadrature_EdgeQuadratureScheme__System_Func_BoSSS_Foundation_Grid_IGridData_BoSSS_Foundation_Quadrature_CellQuadratureScheme_)_edgeSchemeProvider'></a>
`edgeSchemeProvider` [System.Func&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')[IGridData](IGridData.md 'BoSSS.Foundation.Grid.IGridData')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')[EdgeQuadratureScheme](EdgeQuadratureScheme.md 'BoSSS.Foundation.Quadrature.EdgeQuadratureScheme')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')  
  
<a name='BoSSS_Foundation_IEquationComponentExtension_Operator(BoSSS_Foundation_IEquationComponent_int_System_Func_BoSSS_Foundation_Grid_IGridData_BoSSS_Foundation_Quadrature_EdgeQuadratureScheme__System_Func_BoSSS_Foundation_Grid_IGridData_BoSSS_Foundation_Quadrature_CellQuadratureScheme_)_cellSchemeProvider'></a>
`cellSchemeProvider` [System.Func&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')[IGridData](IGridData.md 'BoSSS.Foundation.Grid.IGridData')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')[CellQuadratureScheme](CellQuadratureScheme.md 'BoSSS.Foundation.Quadrature.CellQuadratureScheme')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')  
  
#### Returns
[SpatialOperator](SpatialOperator.md 'BoSSS.Foundation.SpatialOperator')  
