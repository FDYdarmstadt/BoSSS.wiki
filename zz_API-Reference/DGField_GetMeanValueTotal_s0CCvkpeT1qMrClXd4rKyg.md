#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation](BoSSS_Foundation.md 'BoSSS.Foundation').[DGField](DGField.md 'BoSSS.Foundation.DGField')
## DGField.GetMeanValueTotal(CellMask, bool) Method
computes the mean value of this DG field.  
```csharp
public virtual double GetMeanValueTotal(BoSSS.Foundation.Grid.CellMask cm, bool mean=true);
```
#### Parameters
<a name='BoSSS_Foundation_DGField_GetMeanValueTotal(BoSSS_Foundation_Grid_CellMask_bool)_cm'></a>
`cm` [CellMask](CellMask.md 'BoSSS.Foundation.Grid.CellMask')  
optional restriction to computational domain
  
<a name='BoSSS_Foundation_DGField_GetMeanValueTotal(BoSSS_Foundation_Grid_CellMask_bool)_mean'></a>
`mean` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
If false, the return value equals \f$ \int_{\Omega} u \dV \f$,   
otherwise it equals \f$ \frac{  \int_{\Omega} u \dV }{  \int_{\Omega} 1 \dV  } \f$.  
  
#### Returns
[System.Double](https://docs.microsoft.com/en-us/dotnet/api/System.Double 'System.Double')  
