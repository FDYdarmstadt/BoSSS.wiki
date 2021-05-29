#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Quadrature](BoSSS_Foundation_Quadrature.md 'BoSSS.Foundation.Quadrature').[Quadrature&lt;TQuadRule,TDomain&gt;](Quadrature_TQuadRule_TDomain_.md 'BoSSS.Foundation.Quadrature.Quadrature&lt;TQuadRule,TDomain&gt;')
## Quadrature&lt;TQuadRule,TDomain&gt;.NextPart(bool, int, int, int) Method
identifies the chunk of elements (edges or cells), starting from [i0](Quadrature_TQuadRule_TDomain__NextPart_kNOO8S+qxNJunDoVebRsFA.md#BoSSS_Foundation_Quadrature_Quadrature_TQuadRule_TDomain__NextPart(bool_int_int_int)_i0 'BoSSS.Foundation.Quadrature.Quadrature&lt;TQuadRule,TDomain&gt;.NextPart(bool, int, int, int).i0')  
which are all either linear or all non-linear.  
```csharp
protected abstract void NextPart(out bool Linear, out int NoOfElm, int i0, int Len);
```
#### Parameters
<a name='BoSSS_Foundation_Quadrature_Quadrature_TQuadRule_TDomain__NextPart(bool_int_int_int)_Linear'></a>
`Linear` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
on exit, true for linear elements, otherwise false  
  
<a name='BoSSS_Foundation_Quadrature_Quadrature_TQuadRule_TDomain__NextPart(bool_int_int_int)_NoOfElm'></a>
`NoOfElm` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
on exit, the number of elements following [i0](Quadrature_TQuadRule_TDomain__NextPart_kNOO8S+qxNJunDoVebRsFA.md#BoSSS_Foundation_Quadrature_Quadrature_TQuadRule_TDomain__NextPart(bool_int_int_int)_i0 'BoSSS.Foundation.Quadrature.Quadrature&lt;TQuadRule,TDomain&gt;.NextPart(bool, int, int, int).i0') which are all either linear or all non-linear.   
  
<a name='BoSSS_Foundation_Quadrature_Quadrature_TQuadRule_TDomain__NextPart(bool_int_int_int)_i0'></a>
`i0` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
<a name='BoSSS_Foundation_Quadrature_Quadrature_TQuadRule_TDomain__NextPart(bool_int_int_int)_Len'></a>
`Len` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
limit for the maximum chunk size, i.e. [NoOfElm](Quadrature_TQuadRule_TDomain__NextPart_kNOO8S+qxNJunDoVebRsFA.md#BoSSS_Foundation_Quadrature_Quadrature_TQuadRule_TDomain__NextPart(bool_int_int_int)_NoOfElm 'BoSSS.Foundation.Quadrature.Quadrature&lt;TQuadRule,TDomain&gt;.NextPart(bool, int, int, int).NoOfElm') will be bound by [Len](Quadrature_TQuadRule_TDomain__NextPart_kNOO8S+qxNJunDoVebRsFA.md#BoSSS_Foundation_Quadrature_Quadrature_TQuadRule_TDomain__NextPart(bool_int_int_int)_Len 'BoSSS.Foundation.Quadrature.Quadrature&lt;TQuadRule,TDomain&gt;.NextPart(bool, int, int, int).Len').  
  
