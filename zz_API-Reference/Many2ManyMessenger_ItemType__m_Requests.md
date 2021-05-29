#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Comm](BoSSS_Foundation_Comm.md 'BoSSS.Foundation.Comm').[Many2ManyMessenger&lt;ItemType&gt;](Many2ManyMessenger_ItemType_.md 'BoSSS.Foundation.Comm.Many2ManyMessenger&lt;ItemType&gt;')
## Many2ManyMessenger&lt;ItemType&gt;.m_Requests Field
MPI - request - handles for the unblocking receive and send operations;  
the first half of the array contains the requests for receive operations,  
the second half requests for send operations.  
```csharp
private MPI_Request[] m_Requests;
```
#### Field Value
[MPI.Wrappers.MPI_Request](https://docs.microsoft.com/en-us/dotnet/api/MPI.Wrappers.MPI_Request 'MPI.Wrappers.MPI_Request')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')
