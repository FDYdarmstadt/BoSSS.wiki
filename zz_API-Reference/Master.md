#### [BoSSS.Foundation](index.md 'index')
### [BoSSS.Foundation.Comm](BoSSS_Foundation_Comm.md 'BoSSS.Foundation.Comm')
## Master Class
Communication "DatabaseDriver"  
```csharp
public class Master
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; Master  

| Constructors | |
| :--- | :--- |
| [Master()](Master_Master().md 'BoSSS.Foundation.Comm.Master.Master()') |  |

| Fields | |
| :--- | :--- |
| [m_MPIProcessesPerSMP](Master_m_MPIProcessesPerSMP.md 'BoSSS.Foundation.Comm.Master.m_MPIProcessesPerSMP') | see [MPIProcessesPerSMP(int)](Master_MPIProcessesPerSMP_Oo5p5Gpfr5PLIAZeWne6JA.md 'BoSSS.Foundation.Comm.Master.MPIProcessesPerSMP(int)');<br/> |
| [m_MyRank](Master_m_MyRank.md 'BoSSS.Foundation.Comm.Master.m_MyRank') | rank of current process<br/> |
| [m_Size](Master_m_Size.md 'BoSSS.Foundation.Comm.Master.m_Size') | number of processors<br/> |
| [m_SMPRanks](Master_m_SMPRanks.md 'BoSSS.Foundation.Comm.Master.m_SMPRanks') | [SMPRank(int)](Master_SMPRank_kBOAWBDs2fvA4qtoreS4Ew.md 'BoSSS.Foundation.Comm.Master.SMPRank(int)') |
| [m_SMPSize](Master_m_SMPSize.md 'BoSSS.Foundation.Comm.Master.m_SMPSize') | [SMPSize](Master_SMPSize.md 'BoSSS.Foundation.Comm.Master.SMPSize') |

| Properties | |
| :--- | :--- |
| [Comm](Master_Comm.md 'BoSSS.Foundation.Comm.Master.Comm') | the MPI communicator on which the BoSSS context, and the grid, ... 'live' on. Currently,<br/>this is always [MPI.Wrappers.IMPI_CommConstants.WORLD](https://docs.microsoft.com/en-us/dotnet/api/MPI.Wrappers.IMPI_CommConstants.WORLD 'MPI.Wrappers.IMPI_CommConstants.WORLD').<br/> |
| [Hostname](Master_Hostname.md 'BoSSS.Foundation.Comm.Master.Hostname') | name of the compute node of the actual MPI process;<br/> |
| [MyRank](Master_MyRank.md 'BoSSS.Foundation.Comm.Master.MyRank') | rank of current MPI process<br/> |
| [Size](Master_Size.md 'BoSSS.Foundation.Comm.Master.Size') | number of MPI processes<br/> |
| [SMPSize](Master_SMPSize.md 'BoSSS.Foundation.Comm.Master.SMPSize') | number of compute nodes (Symmetric MultiProcessing - nodes) over which <br/>the MPI processes are distributed<br/> |

| Methods | |
| :--- | :--- |
| [MPIProcessesPerSMP(int)](Master_MPIProcessesPerSMP_Oo5p5Gpfr5PLIAZeWne6JA.md 'BoSSS.Foundation.Comm.Master.MPIProcessesPerSMP(int)') | returns the number of MPI processes which are assigned to the compute node (Symmetric MultiProcessing - node)<br/>[_SMPrank](Master_MPIProcessesPerSMP_Oo5p5Gpfr5PLIAZeWne6JA.md#BoSSS_Foundation_Comm_Master_MPIProcessesPerSMP(int)__SMPrank 'BoSSS.Foundation.Comm.Master.MPIProcessesPerSMP(int)._SMPrank').<br/> |
| [SMPEvaluation()](Master_SMPEvaluation().md 'BoSSS.Foundation.Comm.Master.SMPEvaluation()') | detects how the MPI nodes are distributed over compute nodes (SMP nodes)<br/> |
| [SMPRank(int)](Master_SMPRank_kBOAWBDs2fvA4qtoreS4Ew.md 'BoSSS.Foundation.Comm.Master.SMPRank(int)') | for each MPI rank, a number that identifies the compute node (Symmetric MultiProcessing - node)<br/>on which the MPI process is allocated<br/> |
