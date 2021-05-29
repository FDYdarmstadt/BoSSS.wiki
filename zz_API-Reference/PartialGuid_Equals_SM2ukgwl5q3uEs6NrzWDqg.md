#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.IO](BoSSS_Foundation_IO.md 'BoSSS.Foundation.IO').[PartialGuid](PartialGuid.md 'BoSSS.Foundation.IO.PartialGuid')
## PartialGuid.Equals(PartialGuid) Method
Checks of this guid is equal to the given  
[guid](PartialGuid_Equals_SM2ukgwl5q3uEs6NrzWDqg.md#BoSSS_Foundation_IO_PartialGuid_Equals(BoSSS_Foundation_IO_PartialGuid)_guid 'BoSSS.Foundation.IO.PartialGuid.Equals(BoSSS.Foundation.IO.PartialGuid).guid') by comparing only the respective string  
representation <b>up to the length of the shorter guid</b>. As a  
result, this is a diffuse equality comparison.  
```csharp
public bool Equals(BoSSS.Foundation.IO.PartialGuid guid);
```
#### Parameters
<a name='BoSSS_Foundation_IO_PartialGuid_Equals(BoSSS_Foundation_IO_PartialGuid)_guid'></a>
`guid` [PartialGuid](PartialGuid.md 'BoSSS.Foundation.IO.PartialGuid')  
The guid to be compared to.  
  
#### Returns
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
True, if both strings are <b>approximately</b> equal.  
