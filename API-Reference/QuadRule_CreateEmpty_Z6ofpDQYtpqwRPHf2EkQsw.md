#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Quadrature](BoSSS_Foundation_Quadrature.md 'BoSSS.Foundation.Quadrature').[QuadRule](QuadRule.md 'BoSSS.Foundation.Quadrature.QuadRule')
## QuadRule.CreateEmpty(RefElement, int, int) Method
creates a empty (i.e. all entries set to 0.0) [QuadRule](QuadRule.md 'BoSSS.Foundation.Quadrature.QuadRule') object   
with [noOfNodes](QuadRule_CreateEmpty_Z6ofpDQYtpqwRPHf2EkQsw.md#BoSSS_Foundation_Quadrature_QuadRule_CreateEmpty(BoSSS_Foundation_Grid_RefElements_RefElement_int_int)_noOfNodes 'BoSSS.Foundation.Quadrature.QuadRule.CreateEmpty(BoSSS.Foundation.Grid.RefElements.RefElement, int, int).noOfNodes') quadrature nodes.  
```csharp
public static BoSSS.Foundation.Quadrature.QuadRule CreateEmpty(BoSSS.Foundation.Grid.RefElements.RefElement Kref, int noOfNodes, int D);
```
#### Parameters
<a name='BoSSS_Foundation_Quadrature_QuadRule_CreateEmpty(BoSSS_Foundation_Grid_RefElements_RefElement_int_int)_Kref'></a>
`Kref` [RefElement](RefElement.md 'BoSSS.Foundation.Grid.RefElements.RefElement')  
reference element for which this quadrature rule is valid
  
<a name='BoSSS_Foundation_Quadrature_QuadRule_CreateEmpty(BoSSS_Foundation_Grid_RefElements_RefElement_int_int)_noOfNodes'></a>
`noOfNodes` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
  
<a name='BoSSS_Foundation_Quadrature_QuadRule_CreateEmpty(BoSSS_Foundation_Grid_RefElements_RefElement_int_int)_D'></a>
`D` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
spatial dimension
  
#### Returns
[QuadRule](QuadRule.md 'BoSSS.Foundation.Quadrature.QuadRule')  
an empty (i.e. all weights are 0.0) quadrature rule
