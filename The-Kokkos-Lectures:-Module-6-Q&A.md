12:44:34	 From Anders Johansson : Will kokkos arrays in cuda space work with e.g. cupy?
12:47:11	 From Alexander Olivas : What release is Python Interop planned for?
12:47:42	 From Daniel Arndt : @Anders It should work.
12:47:53	 From Alexander Olivas : Sorry, I was asking about timescale for feedback.
12:48:03	 From Alexander Olivas : I can’t unmute.
12:48:18	 From Anders Johansson : cool, thanks! That would be very useful
12:48:19	 From Daisy Hollman : We can be Python 2 compatible pretty easily if necessary, but I don’t know if there’s any demand for that or not
12:49:00	 From Alexander Olivas : I meant what Kokkos release and what that planned release date was.
12:50:34	 From Damien Lebrun-Grandie : @Alexander it works with Kokkos 3.x
12:50:50	 From Alexander Olivas : We have a lot of experience with boost::python and some pybind11 experience and would be willing to kick the tires and provide feedback.
12:52:21	 From Daniel Arndt : @Alexander Great! Please contact us on Slack.
12:52:29	 From Alexander Olivas : Will do.
13:18:52	 From Philipp Grete : Why was the HostPinnedSpace generally faster than the standard CudaSpace for the MPI comm? Is this specific to the Spectrum MPI implemenation on Summit (and is CudaAware MPI still required for HostPinned buffers and, if not, does it make a difference in performance when used versus not) or sth to generally expect?
13:19:35	 From Philipp Grete : (because in both cases I don't expect any explicit host <-> device copy)
13:20:53	 From Peter Bosler : Is “send_list” a dynamic view on this slide?
13:21:47	 From Daisy Hollman : no, it’s a 1D view
13:22:39	 From Daisy Hollman : @Philipp yeah, that’s the theory, but there are bugs.
13:25:30	 From Philipp Grete : also the numbers Christian showed were aggregate numbers combining pack/send/recv/unpack if I recall correctly. Did you also collect data split by pack, unpack, and MPI? Would be interesting to see where the difference stems from.
13:45:05	 From Junchao Zhang : but the performance in this PGAS version will be terrible with multiple compute nodes, since there are many fine grain communications.
13:47:06	 From Kevin Manktelow : A previous slide cautioned against oversubscribing with MPI+Kokkos -- what kind of precautions need to be taken with Kokkos (if any) to protect or watch for that situation?
13:48:08	 From Daniel Arndt : set OMP_NUM_THREADS appropriately if using OpenMP
13:49:00	 From Anders Johansson : Is the remote space on the default device (host/cuda/etc.)?
13:49:56	 From Jan Ciesko : NVSHMEM runs on the Cuda Execution Space, SHMEM and MPI One-Sided runs on the Host Execution Space.
13:50:02	 From Jan Ciesko : Per default
13:52:08	 From Glenn Brook : Thanks!
13:52:13	 From Sean Isaac Geronimo Anderson : Thank you!
13:52:17	 From Martin Pokorny : Thank you
13:52:18	 From Tim Williams :   👏
13:52:23	 From Anders Johansson : Thanks! Very interesting!
13:53:02	 From David Roos Launchbury : thx
13:53:11	 From Minh Bau Luong : Thank you!
13:53:33	 From Jan Ciesko : Juanjo: Yes, we are working on block-synchronous transfer APIs to reduce latency of per-element transfers.
13:54:23	 From Dmitry Mikushin : Sorry, maybe I’ve missed this part: the CUDA-aware MPI, is it already leveraged by default?
13:56:10	 From Dmitry Mikushin : Thanks!
13:56:56	 From Geoff Womeldorff (LANL) : Thanks all!