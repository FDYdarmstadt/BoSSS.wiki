#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Comm](BoSSS_Foundation_Comm.md 'BoSSS.Foundation.Comm')
## Transceiver Class
performs transmission of DG field coordinates (in the border cells of this process) to   
other processes (Transmitter)  
and receives field coordinates from other processes and putts the received values  
into the corresponding memory for external cells.  
```csharp
public class Transceiver
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; Transceiver  

| Constructors | |
| :--- | :--- |
| [Transceiver(DGField[])](Transceiver__ctor_0SDA09S+ikJyJdjv32lpLw.md 'BoSSS.Foundation.Comm.Transceiver.Transceiver(BoSSS.Foundation.DGField[])') | constructor<br/> |
| [Transceiver(ICollection&lt;DGField&gt;)](Transceiver__ctor_VxwyFQ2PnVz4pT23mWLwhg.md 'BoSSS.Foundation.Comm.Transceiver.Transceiver(System.Collections.Generic.ICollection&lt;BoSSS.Foundation.DGField&gt;)') | constructor<br/> |

| Fields | |
| :--- | :--- |
| [m_TRXFields](Transceiver_m_TRXFields.md 'BoSSS.Foundation.Comm.Transceiver.m_TRXFields') |  |

| Methods | |
| :--- | :--- |
| [~Transceiver()](Transceiver_~Transceiver().md 'BoSSS.Foundation.Comm.Transceiver.~Transceiver()') | checks if the call to [TransceiveStartImReturn()](Transceiver_TransceiveStartImReturn().md 'BoSSS.Foundation.Comm.Transceiver.TransceiveStartImReturn()')<br/>is matched by a call to [TransceiveFinish()](Transceiver_TransceiveFinish().md 'BoSSS.Foundation.Comm.Transceiver.TransceiveFinish()') |
| [TransceiveFinish()](Transceiver_TransceiveFinish().md 'BoSSS.Foundation.Comm.Transceiver.TransceiveFinish()') | blocks until the send/receive - processes started by [TransceiveStartImReturn()](Transceiver_TransceiveStartImReturn().md 'BoSSS.Foundation.Comm.Transceiver.TransceiveStartImReturn()')<br/>are complete and returns;<br/> |
| [TransceiveStartImReturn()](Transceiver_TransceiveStartImReturn().md 'BoSSS.Foundation.Comm.Transceiver.TransceiveStartImReturn()') | initiates the send/receive - processes and returns immediately;<br/>Every call of this method must be matched by a later call to [TransceiveFinish()](Transceiver_TransceiveFinish().md 'BoSSS.Foundation.Comm.Transceiver.TransceiveFinish()');<br/> |
