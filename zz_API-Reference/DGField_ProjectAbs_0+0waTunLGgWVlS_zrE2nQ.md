#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation](BoSSS_Foundation.md 'BoSSS.Foundation').[DGField](DGField.md 'BoSSS.Foundation.DGField')
## DGField.ProjectAbs(double, CellMask, DGField[]) Method
accumulates the projection of some vector field to this field, i.e.  
\f[   
  this = this + \alpha \cdot \| \vec{vec} \|.  
\f]  
```csharp
public virtual void ProjectAbs(double alpha, BoSSS.Foundation.Grid.CellMask em, params BoSSS.Foundation.DGField[] vec);
```
#### Parameters
<a name='BoSSS_Foundation_DGField_ProjectAbs(double_BoSSS_Foundation_Grid_CellMask_BoSSS_Foundation_DGField__)_alpha'></a>
`alpha` [System.Double](https://docs.microsoft.com/en-us/dotnet/api/System.Double 'System.Double')  
factor \f$ \alpha \f$ 
  
<a name='BoSSS_Foundation_DGField_ProjectAbs(double_BoSSS_Foundation_Grid_CellMask_BoSSS_Foundation_DGField__)_em'></a>
`em` [CellMask](CellMask.md 'BoSSS.Foundation.Grid.CellMask')  
An optional restriction to the domain in which the projection is computed (it may, e.g.  
be only required in boundary cells, so a computation over the whole domain   
would be a waste of computation power. If null, the computation is carried out in the whole domain;  
  
<a name='BoSSS_Foundation_DGField_ProjectAbs(double_BoSSS_Foundation_Grid_CellMask_BoSSS_Foundation_DGField__)_vec'></a>
`vec` [DGField](DGField.md 'BoSSS.Foundation.DGField')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
vector field \f$ \vec{vec} \f$ 
  
