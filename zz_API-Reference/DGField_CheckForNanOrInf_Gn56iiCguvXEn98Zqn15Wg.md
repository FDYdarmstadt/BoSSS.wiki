#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation](BoSSS_Foundation.md 'BoSSS.Foundation').[DGField](DGField.md 'BoSSS.Foundation.DGField')
## DGField.CheckForNanOrInf(bool, bool, bool) Method
checks whether NAS's or INF's are present in this field  
```csharp
public long CheckForNanOrInf(bool CheckForInf=true, bool CheckForNan=true, bool ExceptionIfFound=true);
```
#### Parameters
<a name='BoSSS_Foundation_DGField_CheckForNanOrInf(bool_bool_bool)_CheckForInf'></a>
`CheckForInf` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
  
<a name='BoSSS_Foundation_DGField_CheckForNanOrInf(bool_bool_bool)_CheckForNan'></a>
`CheckForNan` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
  
<a name='BoSSS_Foundation_DGField_CheckForNanOrInf(bool_bool_bool)_ExceptionIfFound'></a>
`ExceptionIfFound` [System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
if this is true, an ArithmeticException is thrown in case of a  
positive result  
  
#### Returns
[System.Int64](https://docs.microsoft.com/en-us/dotnet/api/System.Int64 'System.Int64')  
The GlobalId of the first cell (depending on the actual  
GlobalID-Permutation [Element.GlobalID](https://docs.microsoft.com/en-us/dotnet/api/Element.GlobalID 'Element.GlobalID'))  
within the actual MPI-process in which an 'illegal value'  
(depending on [CheckForInf](DGField_CheckForNanOrInf_Gn56iiCguvXEn98Zqn15Wg.md#BoSSS_Foundation_DGField_CheckForNanOrInf(bool_bool_bool)_CheckForInf 'BoSSS.Foundation.DGField.CheckForNanOrInf(bool, bool, bool).CheckForInf') and  
[CheckForNan](DGField_CheckForNanOrInf_Gn56iiCguvXEn98Zqn15Wg.md#BoSSS_Foundation_DGField_CheckForNanOrInf(bool_bool_bool)_CheckForNan 'BoSSS.Foundation.DGField.CheckForNanOrInf(bool, bool, bool).CheckForNan')) is found; otherwise, a negative  
number;  
