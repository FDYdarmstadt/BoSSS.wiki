# Aim and focus of the BoSSS code

BoSSS (Bounded Support Spectral Solver) is a flexible framework for the development, evaluation and application of numerical discretization schemes based on the Discontinuous Galerkin (DG) method (see also [Section 2.1](./Core-concepts)). Its development has been initiated in 2008 at the Chair of Fluid Dynamics, TU Darmstadt, in order to establish a general foundation for the development of higher order discretizations for challenging physical problems. Over the years, BoSSS developed into a fully-featured library for discontinuous Galerkin methods, including facilities for workflow management and the rapid prototyping discretization of partial differential equations.

---

**Research codes :** One aim for BoSSS is to serve as a research code: Obviously, it is not the main goal of e.g. a PhD study in mechanical engineering to become a master-class C++ or FORTRAN hacker. The reality, however, is that PhD students with a research topic in the domain of applied numerical methods spend a significant amount of their PhD time on the solution of software issues for which they never got trained. Similar problems persist – in a milder form –on advanced researcher level. 

Especially the complexity of DG methods is :

1.  a barrier for _new researches_ in the field,
2.  a hindrance for experienced researches _exploring new ideas_, and
3.  a formidable obstacle for reviewers trying to _reproduce results_.

The development of BoSSS has thus been initiated to overcome these issues and to bridge the gap between MATLAB prototypes with very limited performance and generality on the one hand, and highly-optimized single-purpose research codes on the other hand.

Therefore, we consider BoSSS a _rapid prototyping_ framework: it allows users to create fully parallel, flexible prototypes for new discretization schemes within hours, which can gradually be scaled up to mature high performance solvers, see also Figure 1.1 and 1.2.

---

**Why C# ?:** While comparable software packages usually employ languages like FORTRAN, C or C++, which are either very limited in terms of programming paradigms or very hard to master for PhD students outside of computer science (e.g. mechanical engineering), BoSSS uses the C#-language, which combines the ease-of-use of Python with the execution speed of C or C++. For a University-based research code, this is a quite unique feature. The reason for the usage of FORTRAN, C or C++, sometimes in combination with Python scripts in comparable software packages are, in our humble option, most of the time purely traditional.

The choice of C#, on the other hand, is a key enabler for a series of interesting features: For instance, a C# program can be compiled once and executed everywhere. this means that a user can develop and compile a code on her or his Mac or Windows laptop, and then execute the code on a Linux-based supercomputer. This is obviously a great improvement in comparison to a traditional High Performance Computing (HPC) workflow, where the code has to be compiled and configured for every computer separately. In addition, the compilation of C# is also much faster than C++ compilation - on a recent machine, the whole BoSSS code (more than 1000 files, 300’000 lines of code and 100’000 lines of comment) can be compiled in less than half a minute.

![BoSSS-philosophy-2](uploads/7ab3e7c67ddb2d4aa8348ab675358a6a/BoSSS-philosophy-2.png)
<figcaption><strong> Figure 1.1</strong> While MATLAB prototypes are usually implemented quickly (at least for simple numerical methods) they usually offer limited performance.On the other side of the spectrum, there are application-specific high-performance codes, tuned towards a specific physical problem. The intention of BoSSS is to bridge this gap: although it is slightly more difficult than MATLAB, it offers higher performance and complete MPI parallelism.</figcaption></figure>


![BoSSS-philosophy-1](uploads/741e7dcaf8f2845a004500c750c536b8/BoSSS-philosophy-1.png)
<figcaption><strong>Figure 1.2</strong> BoSSS allows users to develop sophisticated solvers, using e.g. eXtended discontinuous Galerkin (XDG) or immersed boundary methods (IBM), at a very low coding effort; their benefit is threefold: firstly, users can take advantage of the MPI-parallel, performance-optimized operations for the evaluation of the DG operator, etc.; secondly, users get access to highly customizable, yet proven workflow-management tools, i.e. to BoSSSpad; thirdly, users also profit from the existing utility codebase for file I/O, data import and export (meshing and visualization) and a huge collection of post-processing routines. In addition to that, the user can rely that the operations he employs work correctly, due to the sophisticated testing and verification environment.</figcaption></figure>


---

**Dynamic Interfaces :** A special feature of the BoSSS code is its ability to treat dynamic (fluid) interfaces. This is mainly used for two kinds of applications:

*   Immersed boundary methods: instead of creating a specialized mesh for a particular geometry, the geometry is embedded in a simple background mesh. An advantage of immersed boundary method (IBM) is that it is easy to implement moving geometries (e.g. particle flows, fluid-structure interaction) since no mesh has to be moved. See Figure 1.3 for a simple example.
*   Multiphase flows: these are mixtures of at least two immiscible fluids, e.g. oil in water or water in air. An example is the rising bubble simulation, shown in Figure 1.4.

![Bild_3](uploads/7434e561a3a778450fc8e2415e7bd829/Bild_3.png)*Figure 1.3:Compressible flow simulation over a Gaussian bump, computed with IBM. A Cartesian background mesh is used, and for the bum a so-called level-set representation is used.*
<figcaption><strong>Figure 1.3</strong> Compressible flow simulation over a Gaussian bump, computed with IBM. A Cartesian background mesh is used, and for the bum a so-called level-set representation is used.</figcaption></figure>

![bubble_bild_4](uploads/7fa5466361abafb4258e5a6fc4f1269e/bubble_bild_4.png)
<figcaption><strong>Figure 1.4</strong> The second important application in BoSSS using dynamic interfaces: Incompressible multiphase simulation of a rising bubble.</figcaption></figure>
