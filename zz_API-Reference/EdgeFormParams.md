#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation](BoSSS_Foundation.md 'BoSSS.Foundation')
## EdgeFormParams Struct
parameters on which edge forms (e.g. [IEdgeForm_UxV](IEdgeForm_UxV.md 'BoSSS.Foundation.IEdgeForm_UxV'), [IEdgeform_GradUxV](IEdgeform_GradUxV.md 'BoSSS.Foundation.IEdgeform_GradUxV'), [IEdgeform_UxGradV](IEdgeform_UxGradV.md 'BoSSS.Foundation.IEdgeform_UxGradV'), [IEdgeSource_V](IEdgeSource_V.md 'BoSSS.Foundation.IEdgeSource_V'), [IEdgeSource_GradV](IEdgeSource_GradV.md 'BoSSS.Foundation.IEdgeSource_GradV'))  
may depend.  
```csharp
public struct EdgeFormParams
```

| Fields | |
| :--- | :--- |
| [e0](EdgeFormParams_e0.md 'BoSSS.Foundation.EdgeFormParams.e0') | first edge<br/> |
| [GridDat](EdgeFormParams_GridDat.md 'BoSSS.Foundation.EdgeFormParams.GridDat') | reference to the current grid <br/> |
| [Len](EdgeFormParams_Len.md 'BoSSS.Foundation.EdgeFormParams.Len') | number of edges<br/> |
| [Nodes](EdgeFormParams_Nodes.md 'BoSSS.Foundation.EdgeFormParams.Nodes') | Quadrature nodes in global coordinates. <br/>- 1st index: edge<br/>- 2nd index: quadrature node<br/>- 3rd index: spatial direction<br/> |
| [Normals](EdgeFormParams_Normals.md 'BoSSS.Foundation.EdgeFormParams.Normals') | Edge normals at quadrature nodes. <br/>- 1st index: edge<br/>- 2nd index: quadrature node<br/>- 3rd index: spatial direction<br/> |
| [ParameterVars_IN](EdgeFormParams_ParameterVars_IN.md 'BoSSS.Foundation.EdgeFormParams.ParameterVars_IN') | Values of parameter fields at quadrature nodes, for the IN-cell:<br/>array index: parameter variable, as specified by the parameter mapping (see [ParameterOrdering](IEquationComponent_ParameterOrdering.md 'BoSSS.Foundation.IEquationComponent.ParameterOrdering')); <br/>for each multidimensional array: <br/>- 1st index: cell<br/>- 2nd index: node <br/> |
| [ParameterVars_OUT](EdgeFormParams_ParameterVars_OUT.md 'BoSSS.Foundation.EdgeFormParams.ParameterVars_OUT') | Values of parameter fields at quadrature nodes, for the OUT-cell:<br/>array index: parameter variable, as specified by the parameter mapping (see [ParameterOrdering](IEquationComponent_ParameterOrdering.md 'BoSSS.Foundation.IEquationComponent.ParameterOrdering')); <br/>for each multidimensional array:<br/>- 1st index: cell<br/>- 2nd index: node <br/> |
| [time](EdgeFormParams_time.md 'BoSSS.Foundation.EdgeFormParams.time') | Physical time.<br/> |
