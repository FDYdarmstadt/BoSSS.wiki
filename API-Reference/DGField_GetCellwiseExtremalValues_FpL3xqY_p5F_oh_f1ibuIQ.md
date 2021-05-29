#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation](BoSSS_Foundation.md 'BoSSS.Foundation').[DGField](DGField.md 'BoSSS.Foundation.DGField')
## DGField.GetCellwiseExtremalValues&lt;T1,T2&gt;(T1, T2, CellMask, Func&lt;double,double&gt;) Method
Returns the minimum and the maximum value of [mod](DGField_GetCellwiseExtremalValues_FpL3xqY_p5F_oh_f1ibuIQ.md#BoSSS_Foundation_DGField_GetCellwiseExtremalValues_T1_T2_(T1_T2_BoSSS_Foundation_Grid_CellMask_System_Func_double_double_)_mod 'BoSSS.Foundation.DGField.GetCellwiseExtremalValues&lt;T1,T2&gt;(T1, T2, BoSSS.Foundation.Grid.CellMask, System.Func&lt;double,double&gt;).mod')(this DG field), for each cell;  
```csharp
public void GetCellwiseExtremalValues<T1,T2>(T1 min, T2 max, BoSSS.Foundation.Grid.CellMask cm=null, System.Func<double,double> mod=null)
    where T1 : System.Collections.Generic.IList<double>
    where T2 : System.Collections.Generic.IList<double>;
```
#### Type parameters
<a name='BoSSS_Foundation_DGField_GetCellwiseExtremalValues_T1_T2_(T1_T2_BoSSS_Foundation_Grid_CellMask_System_Func_double_double_)_T1'></a>
`T1`  
  
<a name='BoSSS_Foundation_DGField_GetCellwiseExtremalValues_T1_T2_(T1_T2_BoSSS_Foundation_Grid_CellMask_System_Func_double_double_)_T2'></a>
`T2`  
  
#### Parameters
<a name='BoSSS_Foundation_DGField_GetCellwiseExtremalValues_T1_T2_(T1_T2_BoSSS_Foundation_Grid_CellMask_System_Func_double_double_)_min'></a>
`min` [T1](DGField_GetCellwiseExtremalValues_FpL3xqY_p5F_oh_f1ibuIQ.md#BoSSS_Foundation_DGField_GetCellwiseExtremalValues_T1_T2_(T1_T2_BoSSS_Foundation_Grid_CellMask_System_Func_double_double_)_T1 'BoSSS.Foundation.DGField.GetCellwiseExtremalValues&lt;T1,T2&gt;(T1, T2, BoSSS.Foundation.Grid.CellMask, System.Func&lt;double,double&gt;).T1')  
Vector, with the same number of entries as the cell mask [cm](DGField_GetCellwiseExtremalValues_FpL3xqY_p5F_oh_f1ibuIQ.md#BoSSS_Foundation_DGField_GetCellwiseExtremalValues_T1_T2_(T1_T2_BoSSS_Foundation_Grid_CellMask_System_Func_double_double_)_cm 'BoSSS.Foundation.DGField.GetCellwiseExtremalValues&lt;T1,T2&gt;(T1, T2, BoSSS.Foundation.Grid.CellMask, System.Func&lt;double,double&gt;).cm');  
On exit, the approximate local minimum within the cell.  
  
<a name='BoSSS_Foundation_DGField_GetCellwiseExtremalValues_T1_T2_(T1_T2_BoSSS_Foundation_Grid_CellMask_System_Func_double_double_)_max'></a>
`max` [T2](DGField_GetCellwiseExtremalValues_FpL3xqY_p5F_oh_f1ibuIQ.md#BoSSS_Foundation_DGField_GetCellwiseExtremalValues_T1_T2_(T1_T2_BoSSS_Foundation_Grid_CellMask_System_Func_double_double_)_T2 'BoSSS.Foundation.DGField.GetCellwiseExtremalValues&lt;T1,T2&gt;(T1, T2, BoSSS.Foundation.Grid.CellMask, System.Func&lt;double,double&gt;).T2')  
Vector, with the same number of entries as the cell mask [cm](DGField_GetCellwiseExtremalValues_FpL3xqY_p5F_oh_f1ibuIQ.md#BoSSS_Foundation_DGField_GetCellwiseExtremalValues_T1_T2_(T1_T2_BoSSS_Foundation_Grid_CellMask_System_Func_double_double_)_cm 'BoSSS.Foundation.DGField.GetCellwiseExtremalValues&lt;T1,T2&gt;(T1, T2, BoSSS.Foundation.Grid.CellMask, System.Func&lt;double,double&gt;).cm');  
On exit, the approximate local maximum within the cell.  
  
<a name='BoSSS_Foundation_DGField_GetCellwiseExtremalValues_T1_T2_(T1_T2_BoSSS_Foundation_Grid_CellMask_System_Func_double_double_)_cm'></a>
`cm` [CellMask](CellMask.md 'BoSSS.Foundation.Grid.CellMask')  
optional domain restriction  
  
<a name='BoSSS_Foundation_DGField_GetCellwiseExtremalValues_T1_T2_(T1_T2_BoSSS_Foundation_Grid_CellMask_System_Func_double_double_)_mod'></a>
`mod` [System.Func&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')[System.Double](https://docs.microsoft.com/en-us/dotnet/api/System.Double 'System.Double')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')[System.Double](https://docs.microsoft.com/en-us/dotnet/api/System.Double 'System.Double')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')  
optimal modifier, which e.g. may select the absolute value; if null, the identity function;  
  
