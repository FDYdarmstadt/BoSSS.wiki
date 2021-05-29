#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation](BoSSS_Foundation.md 'BoSSS.Foundation')
## VolumFormParams Struct
parameters on which volume forms   
(e.g. [IVolumeForm_UxV](IVolumeForm_UxV.md 'BoSSS.Foundation.IVolumeForm_UxV'), [IVolumeForm_GradUxV](IVolumeForm_GradUxV.md 'BoSSS.Foundation.IVolumeForm_GradUxV'), [IVolumeForm_UxGradV](IVolumeForm_UxGradV.md 'BoSSS.Foundation.IVolumeForm_UxGradV'), [IVolumeForm_GradUxGradV](IVolumeForm_GradUxGradV.md 'BoSSS.Foundation.IVolumeForm_GradUxGradV'))  
may depend.  
```csharp
public struct VolumFormParams
```

| Fields | |
| :--- | :--- |
| [GridDat](VolumFormParams_GridDat.md 'BoSSS.Foundation.VolumFormParams.GridDat') | reference to the current grid <br/> |
| [j0](VolumFormParams_j0.md 'BoSSS.Foundation.VolumFormParams.j0') | first cell<br/> |
| [Len](VolumFormParams_Len.md 'BoSSS.Foundation.VolumFormParams.Len') | number of cells<br/> |
| [ParameterVars](VolumFormParams_ParameterVars.md 'BoSSS.Foundation.VolumFormParams.ParameterVars') | Values of parameter fields at quadrature nodes<br /><br/>array index: parameter variable, as specified by the parameter mapping (see [ParameterOrdering](IEquationComponent_ParameterOrdering.md 'BoSSS.Foundation.IEquationComponent.ParameterOrdering')); <br /><br/>for each multidimensional array: <br/> - 1st index: cell <br/> - 2nd index: node <br/> |
| [time](VolumFormParams_time.md 'BoSSS.Foundation.VolumFormParams.time') | Physical time.<br/> |
| [Xglobal](VolumFormParams_Xglobal.md 'BoSSS.Foundation.VolumFormParams.Xglobal') | quadrature nodes in global coordinates<br/> - 1st index: cell <br/> - 2nd index: quad node <br/> - 3rd index: spatial direction <br/> |
