#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.IO](BoSSS_Foundation_IO.md 'BoSSS.Foundation.IO')
## PartialGuid Struct
The first part of a full [System.Guid](https://docs.microsoft.com/en-us/dotnet/api/System.Guid 'System.Guid'). Useful for the selection  
of objects without having to specify the full-length  
[System.Guid](https://docs.microsoft.com/en-us/dotnet/api/System.Guid 'System.Guid').  
```csharp
public struct PartialGuid :
System.IComparable,
System.IComparable<BoSSS.Foundation.IO.PartialGuid>,
System.IEquatable<BoSSS.Foundation.IO.PartialGuid>
```

Implements [System.IComparable](https://docs.microsoft.com/en-us/dotnet/api/System.IComparable 'System.IComparable'), [System.IComparable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.IComparable-1 'System.IComparable`1')[PartialGuid](PartialGuid.md 'BoSSS.Foundation.IO.PartialGuid')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.IComparable-1 'System.IComparable`1'), [System.IEquatable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.IEquatable-1 'System.IEquatable`1')[PartialGuid](PartialGuid.md 'BoSSS.Foundation.IO.PartialGuid')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.IEquatable-1 'System.IEquatable`1')  

| Constructors | |
| :--- | :--- |
| [PartialGuid(string)](PartialGuid__ctor_81cr1tbLOJqpxq9JUBna3w.md 'BoSSS.Foundation.IO.PartialGuid.PartialGuid(string)') | Initializes a new instance of the [PartialGuid](PartialGuid.md 'BoSSS.Foundation.IO.PartialGuid') struct.<br/> |

| Fields | |
| :--- | :--- |
| [guid](PartialGuid_guid.md 'BoSSS.Foundation.IO.PartialGuid.guid') | Use a full guid as internal storage so that validation routines are<br/>automatically reused<br/> |
| [GUID_LENGTH](PartialGuid_GUID_LENGTH.md 'BoSSS.Foundation.IO.PartialGuid.GUID_LENGTH') | The length of a guid  |
| [significantLength](PartialGuid_significantLength.md 'BoSSS.Foundation.IO.PartialGuid.significantLength') | The number of digits of [guid](PartialGuid_guid.md 'BoSSS.Foundation.IO.PartialGuid.guid') that are significant for<br/>this guid (i.e., the length of this partial guid)<br/> |

| Methods | |
| :--- | :--- |
| [CompareTo(PartialGuid)](PartialGuid_CompareTo_qkhWcmpp5G5Onueuos1aMA.md 'BoSSS.Foundation.IO.PartialGuid.CompareTo(BoSSS.Foundation.IO.PartialGuid)') | Compares this guid to the given [other](PartialGuid_CompareTo_qkhWcmpp5G5Onueuos1aMA.md#BoSSS_Foundation_IO_PartialGuid_CompareTo(BoSSS_Foundation_IO_PartialGuid)_other 'BoSSS.Foundation.IO.PartialGuid.CompareTo(BoSSS.Foundation.IO.PartialGuid).other') by<br/>comparing the respective string representations.<br/> |
| [CompareTo(object)](PartialGuid_CompareTo_DGor_AZzYqFVUAU7OnaKgQ.md 'BoSSS.Foundation.IO.PartialGuid.CompareTo(object)') | See [CompareTo(PartialGuid)](PartialGuid_CompareTo_qkhWcmpp5G5Onueuos1aMA.md 'BoSSS.Foundation.IO.PartialGuid.CompareTo(BoSSS.Foundation.IO.PartialGuid)') |
| [Equals(PartialGuid)](PartialGuid_Equals_SM2ukgwl5q3uEs6NrzWDqg.md 'BoSSS.Foundation.IO.PartialGuid.Equals(BoSSS.Foundation.IO.PartialGuid)') | Checks of this guid is equal to the given<br/>[guid](PartialGuid_Equals_SM2ukgwl5q3uEs6NrzWDqg.md#BoSSS_Foundation_IO_PartialGuid_Equals(BoSSS_Foundation_IO_PartialGuid)_guid 'BoSSS.Foundation.IO.PartialGuid.Equals(BoSSS.Foundation.IO.PartialGuid).guid') by comparing only the respective string<br/>representation . As a<br/>result, this is a diffuse equality comparison.<br/> |
| [Equals(object)](PartialGuid_Equals_N2YQFFqDFM4dZ7u0e14rfQ.md 'BoSSS.Foundation.IO.PartialGuid.Equals(object)') | See [Equals(PartialGuid)](PartialGuid_Equals_SM2ukgwl5q3uEs6NrzWDqg.md 'BoSSS.Foundation.IO.PartialGuid.Equals(BoSSS.Foundation.IO.PartialGuid)') |
| [GetHashCode()](PartialGuid_GetHashCode().md 'BoSSS.Foundation.IO.PartialGuid.GetHashCode()') | Returns a hash code for this instance.<br/> |
| [ToString()](PartialGuid_ToString().md 'BoSSS.Foundation.IO.PartialGuid.ToString()') | Returns a [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String') that represents this<br/>instance.<br/> |

| Operators | |
| :--- | :--- |
| [operator ==(PartialGuid, PartialGuid)](PartialGuid_op_Equality_070M36fRTJQw0pBEksoryQ.md 'BoSSS.Foundation.IO.PartialGuid.op_Equality(BoSSS.Foundation.IO.PartialGuid, BoSSS.Foundation.IO.PartialGuid)') | See [Equals(PartialGuid)](PartialGuid_Equals_SM2ukgwl5q3uEs6NrzWDqg.md 'BoSSS.Foundation.IO.PartialGuid.Equals(BoSSS.Foundation.IO.PartialGuid)') |
| [implicit operator PartialGuid(string)](PartialGuid_op_Implicit_y6ZVm30_FzMqHKdWDZVqiw.md 'BoSSS.Foundation.IO.PartialGuid.op_Implicit BoSSS.Foundation.IO.PartialGuid(string)') | Implicit conversion from a string to a partial guid<br/> |
| [implicit operator PartialGuid(Guid)](PartialGuid_op_Implicit_0PtHRR8hmoLfUO1YdB3yTg.md 'BoSSS.Foundation.IO.PartialGuid.op_Implicit BoSSS.Foundation.IO.PartialGuid(System.Guid)') | Implicit conversion from a [System.Guid](https://docs.microsoft.com/en-us/dotnet/api/System.Guid 'System.Guid') to a partial guid.<br/> |
| [operator !=(PartialGuid, PartialGuid)](PartialGuid_op_Inequality_QMshpVLLpCAXyuIGqBRGZA.md 'BoSSS.Foundation.IO.PartialGuid.op_Inequality(BoSSS.Foundation.IO.PartialGuid, BoSSS.Foundation.IO.PartialGuid)') | Negation of [Equals(PartialGuid)](PartialGuid_Equals_SM2ukgwl5q3uEs6NrzWDqg.md 'BoSSS.Foundation.IO.PartialGuid.Equals(BoSSS.Foundation.IO.PartialGuid)') |
