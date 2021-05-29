#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Grid.RefElements](BoSSS_Foundation_Grid_RefElements.md 'BoSSS.Foundation.Grid.RefElements').[RefElement](RefElement.md 'BoSSS.Foundation.Grid.RefElements.RefElement')
## RefElement.GetBruteForceQuadRule(int, int) Method
Provides a brute-force quadrature rule (suitable for integrating   
```csharp
public virtual BoSSS.Foundation.Quadrature.QuadRule GetBruteForceQuadRule(int NoOfSubDiv, int BaseRuleOrder);
```
#### Parameters
<a name='BoSSS_Foundation_Grid_RefElements_RefElement_GetBruteForceQuadRule(int_int)_NoOfSubDiv'></a>
`NoOfSubDiv` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
depth of the subdivision-tree which is used to construct the   
brute-force - rule (see [GetSubdivisionTree(int)](RefElement_GetSubdivisionTree_hLur6QWJy1vHpR5SW7wHsw.md 'BoSSS.Foundation.Grid.RefElements.RefElement.GetSubdivisionTree(int)'));  
  
<a name='BoSSS_Foundation_Grid_RefElements_RefElement_GetBruteForceQuadRule(int_int)_BaseRuleOrder'></a>
`BaseRuleOrder` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
quad rule order of the base rule which is "multiplied"  
  
#### Returns
[QuadRule](QuadRule.md 'BoSSS.Foundation.Quadrature.QuadRule')  
