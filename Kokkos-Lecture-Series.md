# The Kokkos Lectures

*First Held: July-September 2020*

The following  Kokkos Lecture series presents an extensive introduction into everything necessary to start using Kokkos to write performance portable code. The Kokkos Lectures consist of 2-hour lectures and associated exercises. If you have question please join our slack channel at https://kokkosteam.slack.com

The first instance of the training is currently running. We will update this page with links to the recording, and Q&A when they become available. For updates and questions on the currently running series please visit: https://github.com/kokkos/kokkos-tutorials/issues/38

### Office Hours Tuesday 3-5PM ET: [login-info](https://github.com/kokkos/kokkos-tutorials/issues/38#issuecomment-661391100)

## Contents of the Lectures

This is a preliminary outline of the training. We are keeping a 9th day in reserve for anticipated schedule slippage. The lectures will be held Fridays: 10:00-12:00 MT (12:00-14:00 ET; 9:00-11:00 PT).

- Module 1: Introduction 07/17/2020 [ [Slides](https://github.com/kokkos/kokkos-tutorials/blob/main/LectureSeries/KokkosTutorial_01_Introduction.pdf) ] [ [Recording](https://youtu.be/rUIcWtFU5qM) ] [ [Q&A](https://github.com/kokkos/kokkos-tutorials/wiki/The-Kokkos-Lectures:-Module-1-Q&A) ]
  - [Introduction](https://www.youtube.com/watch?v=rUIcWtFU5qM&feature=youtu.be&t=698)
  - [Concepts for Data Parallelism](https://www.youtube.com/watch?v=rUIcWtFU5qM&feature=youtu.be&t=2481)
  - [Data parallel patterns](https://www.youtube.com/watch?v=rUIcWtFU5qM&feature=youtu.be&t=3000)
  - [Building Applications with Kokkos](https://www.youtube.com/watch?v=rUIcWtFU5qM&feature=youtu.be&t=4986)
- Module 2:  Views and Spaces 07/24/2020 [ [Slides](https://github.com/kokkos/kokkos-tutorials/blob/main/LectureSeries/KokkosTutorial_02_ViewsAndSpaces.pdf) ] [ [Recording](https://youtu.be/O-asHTtO7O4) ] [ [Q&A](https://github.com/kokkos/kokkos-tutorials/wiki/The-Kokkos-Lectures:-Module-2-Q&A) ]
  - [Views](https://www.youtube.com/watch?v=O-asHTtO7O4&feature=youtu.be&t=1413)
  - [Execution and Memory Spaces](https://www.youtube.com/watch?v=O-asHTtO7O4&feature=youtu.be&t=2390)
  - [Managing memory access patterns for performance portability](https://www.youtube.com/watch?v=O-asHTtO7O4&feature=youtu.be&t=4336)
  - [Advanced Reductions](https://www.youtube.com/watch?v=O-asHTtO7O4&feature=youtu.be&t=5592)
- Module 3: Data Structures and MDRange 07/31/2020 [ [Slides](https://github.com/kokkos/kokkos-tutorials/blob/main/LectureSeries/KokkosTutorial_03_MDRangeMoreViews.pdf) ] [ [Recording](https://youtu.be/nGyJS8u-6GY) ] [ [Q&A](https://github.com/kokkos/kokkos-tutorials/wiki/The-Kokkos-Lectures:-Module-3-Q&A) ]
  - [Tightly Nested Loops with
MDRangePolicy](https://www.youtube.com/watch?v=nGyJS8u-6GY&feature=youtu.be&t=1319)
  - [Subviews: Taking slices of Views](https://www.youtube.com/watch?v=nGyJS8u-6GY&feature=youtu.be&t=2185) 
  - [Unmanaged Views: Dealing with external memory](https://www.youtube.com/watch?v=nGyJS8u-6GY&feature=youtu.be&t=3189)
  - [Thread safety and atomic operations](https://www.youtube.com/watch?v=nGyJS8u-6GY&feature=youtu.be&t=3901)
  - [ScatterView](https://www.youtube.com/watch?v=nGyJS8u-6GY&t=4884s)
  - [DualView](https://www.youtube.com/watch?v=nGyJS8u-6GY&feature=youtu.be&t=5465)
- Module 4: Hierarchical Parallelism 08/07/2020 [ [Slides](https://github.com/kokkos/kokkos-tutorials/blob/main/LectureSeries/KokkosTutorial_04_HierarchicalParallelism.pdf) ] [ [Recording](https://youtu.be/s9ecpeWRePs) ] [ [Q&A](https://github.com/kokkos/kokkos-tutorials/wiki/The-Kokkos-Lectures:-Module-4-Q&A) ]
  - [Hierarchical parallelism](https://www.youtube.com/watch?v=s9ecpeWRePs&feature=youtu.be&t=2036)
  - [Scratch memory](https://www.youtube.com/watch?v=s9ecpeWRePs&feature=youtu.be&t=4333)
  - [Unique Token](https://www.youtube.com/watch?v=s9ecpeWRePs&feature=youtu.be&t=5615)
- Module 5: Streams, Tasking and SIMD 08/14/2020 [ [Slides](https://github.com/kokkos/kokkos-tutorials/blob/main/LectureSeries/KokkosTutorial_05_SIMDStreamsTasking.pdf) ] [ [Recording]( https://youtu.be/xEAyOod57-c ) ] [ [Q&A](https://github.com/kokkos/kokkos-tutorials/wiki/The-Kokkos-Lectures:-Module-5-Q&A) ]
  - [SIMD](https://www.youtube.com/watch?v=xEAyOod57-c&feature=youtu.be&t=1510)
  - [Asynchronicity and Streams](https://www.youtube.com/watch?v=xEAyOod57-c&feature=youtu.be&t=2949) 
  - [Task parallelism](https://www.youtube.com/watch?v=xEAyOod57-c&feature=youtu.be&t=4541)
- Module 6: Fortran, Python, MPI and PGAS 08/21/2020 [ [Slides](https://github.com/kokkos/kokkos-tutorials/blob/main/LectureSeries/KokkosTutorial_06_FortranPythonMPIAndPGAS.pdf) ] [ [ Recording ](https://youtu.be/1J3JQ3d3cRc) ] [ [Q&A](https://github.com/kokkos/kokkos-tutorials/wiki/The-Kokkos-Lectures:-Module-6-Q&A) ]
  - [Fortran InterOp](https://www.youtube.com/watch?v=1J3JQ3d3cRc&feature=youtu.be&t=1298)
  - [Python InterOp](https://www.youtube.com/watch?v=1J3JQ3d3cRc&feature=youtu.be&t=2115)
  - [MPI - Kokkos Interoperability](https://www.youtube.com/watch?v=1J3JQ3d3cRc&feature=youtu.be&t=2732)
  - [Kokkos Remote Spaces: Support for PGAS in Kokkos](https://www.youtube.com/watch?v=1J3JQ3d3cRc&feature=youtu.be&t=5050)
- Module 7: Tools 08/28/2020 [ [Slides](https://github.com/kokkos/kokkos-tutorials/blob/main/LectureSeries/KokkosTutorial_07_Tools.pdf) ] [ [Recording](https://www.youtube.com/watch?v=MH6zFYGw0HU) ] [ [Q&A](https://github.com/kokkos/kokkos-tutorials/wiki/The-Kokkos-Lectures:-Module-7-Q&A) ]
  - [Kokkos Tools](https://www.youtube.com/watch?v=MH6zFYGw0HU&feature=youtu.be&t=1275)
  - [Vendor and Independent Profiling GUIs](https://www.youtube.com/watch?v=MH6zFYGw0HU&feature=youtu.be&t=2996)
  - [Tuning](https://www.youtube.com/watch?v=MH6zFYGw0HU&feature=youtu.be&t=3705)
  - [Custom Tools](https://www.youtube.com/watch?v=MH6zFYGw0HU&feature=youtu.be&t=4960)
  - [Clang Based Static Analysis](https://www.youtube.com/watch?v=MH6zFYGw0HU&feature=youtu.be&t=5697)
- Module 8: Kokkos Kernels 09/04/2020 [ [Slides](https://github.com/kokkos/kokkos-tutorials/blob/main/LectureSeries/KokkosTutorial_08_KokkosKernels.pdf) ] [ [Recording](https://www.youtube.com/watch?v=_qD4X66MQF8) ] [ [Q&A](https://github.com/kokkos/kokkos-tutorials/wiki/The-Kokkos-Lectures:-Module-8-Q&A) ]
  - [Kokkos Kernels: Library Based Approach for Performance Portable Sparse/Dense linear algebra and Graph Kernels](https://www.youtube.com/watch?v=_qD4X66MQF8&feature=youtu.be&t=1166)
  - [BLAS and LAPACK](https://www.youtube.com/watch?v=_qD4X66MQF8&feature=youtu.be&t=2045)
  - [Batched BLAS and LAPACK](https://www.youtube.com/watch?v=_qD4X66MQF8&feature=youtu.be&t=2601)
  - [Sparse Linear Algebra](https://www.youtube.com/watch?v=_qD4X66MQF8&feature=youtu.be&t=3490)
  - [Graph Kernels](https://www.youtube.com/watch?v=_qD4X66MQF8&feature=youtu.be&t=4387)
  - [Sparse Solvers](https://www.youtube.com/watch?v=_qD4X66MQF8&feature=youtu.be&t=4963)
  - [Sparse Solvers 2](https://www.youtube.com/watch?v=_qD4X66MQF8&feature=youtu.be&t=5444)
  - [Building Applications with Kokkos Kernels](https://www.youtube.com/watch?v=_qD4X66MQF8&feature=youtu.be&t=6237)
## How to Attend

- The lecture series is available to everyone
- No-cost registration is necessary, meeting password will be send to registrants.
- For the exercises access to an NVIDIA GPU system or AMD GPU system with up-to-date software stack is recommended. 

## Additional Lectures

### Kokkos Tools Lecture Series

This is an in-depth dive into the tools interface, with sections on autotuning, UVM profiling, and many other advanced topics

- [Introduction](https://vimeo.com/manage/videos/594831584)
- [Simple Tools](https://vimeo.com/manage/videos/594833133)
- [Caliper](https://vimeo.com/manage/videos/594833868)
- [Third Party Tools](https://vimeo.com/manage/videos/594834779)
- [Autotuning](https://vimeo.com/manage/videos/594887603)
- [Advanced Topics](https://vimeo.com/manage/videos/594887304)

