#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.IO](BoSSS_Foundation_IO.md 'BoSSS.Foundation.IO').[Utils](Utils.md 'BoSSS.Foundation.IO.Utils')
## Utils.CreateCombinedString(string, string, int, int, string) Method
Concatenate two strings with a combination string in between  
```csharp
public static string CreateCombinedString(string s1, string s2, int maxLength1, int maxLength2, string combineString);
```
#### Parameters
<a name='BoSSS_Foundation_IO_Utils_CreateCombinedString(string_string_int_int_string)_s1'></a>
`s1` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
First string
  
<a name='BoSSS_Foundation_IO_Utils_CreateCombinedString(string_string_int_int_string)_s2'></a>
`s2` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
Second string
  
<a name='BoSSS_Foundation_IO_Utils_CreateCombinedString(string_string_int_int_string)_maxLength1'></a>
`maxLength1` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
Maximum length of the first string in the output  
  
<a name='BoSSS_Foundation_IO_Utils_CreateCombinedString(string_string_int_int_string)_maxLength2'></a>
`maxLength2` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
Maximum length of the second string in the output  
  
<a name='BoSSS_Foundation_IO_Utils_CreateCombinedString(string_string_int_int_string)_combineString'></a>
`combineString` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
String appearing in the middle between (the cutted)  
[s1](Utils_CreateCombinedString_7acjYnMAGJI2s4RbPX+2MA.md#BoSSS_Foundation_IO_Utils_CreateCombinedString(string_string_int_int_string)_s1 'BoSSS.Foundation.IO.Utils.CreateCombinedString(string, string, int, int, string).s1') and [s2](Utils_CreateCombinedString_7acjYnMAGJI2s4RbPX+2MA.md#BoSSS_Foundation_IO_Utils_CreateCombinedString(string_string_int_int_string)_s2 'BoSSS.Foundation.IO.Utils.CreateCombinedString(string, string, int, int, string).s2').  
  
#### Returns
[System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
[s1](Utils_CreateCombinedString_7acjYnMAGJI2s4RbPX+2MA.md#BoSSS_Foundation_IO_Utils_CreateCombinedString(string_string_int_int_string)_s1 'BoSSS.Foundation.IO.Utils.CreateCombinedString(string, string, int, int, string).s1') + [combineString](Utils_CreateCombinedString_7acjYnMAGJI2s4RbPX+2MA.md#BoSSS_Foundation_IO_Utils_CreateCombinedString(string_string_int_int_string)_combineString 'BoSSS.Foundation.IO.Utils.CreateCombinedString(string, string, int, int, string).combineString')  
            + [s2](Utils_CreateCombinedString_7acjYnMAGJI2s4RbPX+2MA.md#BoSSS_Foundation_IO_Utils_CreateCombinedString(string_string_int_int_string)_s2 'BoSSS.Foundation.IO.Utils.CreateCombinedString(string, string, int, int, string).s2') with the additional constraint that  
            [s1](Utils_CreateCombinedString_7acjYnMAGJI2s4RbPX+2MA.md#BoSSS_Foundation_IO_Utils_CreateCombinedString(string_string_int_int_string)_s1 'BoSSS.Foundation.IO.Utils.CreateCombinedString(string, string, int, int, string).s1') and [s2](Utils_CreateCombinedString_7acjYnMAGJI2s4RbPX+2MA.md#BoSSS_Foundation_IO_Utils_CreateCombinedString(string_string_int_int_string)_s2 'BoSSS.Foundation.IO.Utils.CreateCombinedString(string, string, int, int, string).s2') will be chopped  
            according to [maxLength1](Utils_CreateCombinedString_7acjYnMAGJI2s4RbPX+2MA.md#BoSSS_Foundation_IO_Utils_CreateCombinedString(string_string_int_int_string)_maxLength1 'BoSSS.Foundation.IO.Utils.CreateCombinedString(string, string, int, int, string).maxLength1') and  
            [maxLength2](Utils_CreateCombinedString_7acjYnMAGJI2s4RbPX+2MA.md#BoSSS_Foundation_IO_Utils_CreateCombinedString(string_string_int_int_string)_maxLength2 'BoSSS.Foundation.IO.Utils.CreateCombinedString(string, string, int, int, string).maxLength2') respectively.  
            
### Remarks
[combineString](Utils_CreateCombinedString_7acjYnMAGJI2s4RbPX+2MA.md#BoSSS_Foundation_IO_Utils_CreateCombinedString(string_string_int_int_string)_combineString 'BoSSS.Foundation.IO.Utils.CreateCombinedString(string, string, int, int, string).combineString') will be omitted if either of the  
            strings to be combined is null.  
            
