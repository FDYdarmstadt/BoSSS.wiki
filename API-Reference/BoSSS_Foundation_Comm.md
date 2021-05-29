#### [BoSSS.Foundation](index.md 'index')
## BoSSS.Foundation.Comm Namespace

| Classes | |
| :--- | :--- |
| [Many2ManyMessenger&lt;ItemType&gt;](Many2ManyMessenger_ItemType_.md 'BoSSS.Foundation.Comm.Many2ManyMessenger&lt;ItemType&gt;') | Performs the exchange of general messages (i.e. an array of [ItemType](Many2ManyMessenger_ItemType_.md#BoSSS_Foundation_Comm_Many2ManyMessenger_ItemType__ItemType 'BoSSS.Foundation.Comm.Many2ManyMessenger&lt;ItemType&gt;.ItemType')'s)<br/>from each process to various other processes;<br/> |
| [Many2ManyMessenger&lt;ItemType&gt;.Buffer](Many2ManyMessenger_ItemType__Buffer.md 'BoSSS.Foundation.Comm.Many2ManyMessenger&lt;ItemType&gt;.Buffer') |  |
| [Master](Master.md 'BoSSS.Foundation.Comm.Master') | Communication "DatabaseDriver"<br/> |
| [Permutation](Permutation.md 'BoSSS.Foundation.Comm.Permutation') | An MPI-parallel data structure to store permutations.<br/> |
| [Transceiver](Transceiver.md 'BoSSS.Foundation.Comm.Transceiver') | performs transmission of DG field coordinates (in the border cells of this process) to <br/>other processes (Transmitter)<br/>and receives field coordinates from other processes and putts the received values<br/>into the corresponding memory for external cells.<br/> |
| [VectorTransceiver_Ext](VectorTransceiver_Ext.md 'BoSSS.Foundation.Comm.VectorTransceiver_Ext') | extension methods for MPI communication.<br/> |
| [VectorTransceiver&lt;T,V&gt;](VectorTransceiver_T_V_.md 'BoSSS.Foundation.Comm.VectorTransceiver&lt;T,V&gt;') | transceiver for an arbitrary vector<br/> |

| Structs | |
| :--- | :--- |
| [Permutation.PermutationEntry](Permutation_PermutationEntry.md 'BoSSS.Foundation.Comm.Permutation.PermutationEntry') | Helper structure to transmit permutation entries over the <br/>network<br/> |
