12:07:31	 From Junchao Zhang : Is it expensive to construct an unmanaged view? I mean, can I put it in a loop body?
12:08:46	 From Daniel Arndt : It's not allocating memory or initializing so it's rather cheap.
12:09:17	 From Junchao Zhang : Great. Thanks
12:14:32	 From Junchao Zhang : Is Kokkos:fence() cudaDeviceSynchronize() or cudaStreamSynchronize() if I the execution space is Cuda?
12:15:14	 From Daniel Arndt : Kokkos::fence() fences all spaces, so it's  cudaDeviceSynchronize().
12:15:40	 From Junchao Zhang : how to sync a specific stream?
12:15:54	 From Daniel Arndt : On the other hand, you can create instances of execution_spaces and call fence() on these. That corresponds to udaStreamSynchronize().
12:16:10	 From Damien Lebrun-Grandie : We will cover streams next week
12:16:18	 From Junchao Zhang : OK. thanks
12:16:34	 From Daisy Hollman : @Junchao but you call the fence function on the execution space corresponding to the stream
12:16:46	 From Daisy Hollman : it’s exactly what you’d expect, hopefully
12:17:11	 From Junchao Zhang : that makes sense. thanks.
12:17:32	 From Anders Johansson : How should the tiling be chosen for OpenMP?
12:18:47	 From Daisy Hollman : trial and error at the moment
12:19:03	 From Anders Johansson : okay, thanks
12:19:03	 From Daisy Hollman : but we have autotuning for this coming in 3.3
12:19:12	 From Anders Johansson : cool!
12:20:07	 From Daisy Hollman : but seriously, either autotuning or trial and error is how pretty much everyone determines tiling size. multiple loop optimization is a really, really complicated problem
12:20:19	 From Daisy Hollman : That’s why things like ATLAS exist
12:20:25	 From Martin Pokorny : Is there any way to avoid tiled iteration completely?
12:21:28	 From Daisy Hollman : don’t use MDRangePolicy?
12:21:39	 From Junchao Zhang : Is it  worth doing tiling on GPUs?
12:21:47	 From Daisy Hollman : or you can use tile sizes equal to your iteration bounds if you don’t want any tiling
12:21:55	 From Daisy Hollman : @junchao generally yes
12:22:24	 From Daisy Hollman : but it varies from gpu to gpu how you want to tile. That’s why we really need autotuning
12:22:25	 From Martin Pokorny : Yeah, I was wondering if there is a special value to get that without explicitly setting the tile size that way.
12:30:04	 From Daisy Hollman : not currently. We’ve had several requests for that and it’s on our todo list, but not currently high priority
12:52:14	 From Ben Shealy : does TeamThreadRange use dynamic parallelism with CUDA?
12:55:29	 From Daisy Hollman : It doesn’t even have the same semantics as dynamic parallelism
12:55:51	 From Daisy Hollman : parallel_for on TeamThreadRange is not a fork/join operation
12:55:56	 From Daisy Hollman : in other words
12:56:08	 From Anders Johansson : Are there multidimensional versions of TeamPolicy and TeamThreadRange? (e.g. if I have 5 nested loops and want a 2d-grid of teams doing 3-dimensional loops)
12:56:10	 From Daisy Hollman : (Everyone makes that mistake the first time they see this)
12:56:14	 From Daisy Hollman : no
12:56:16	 From Daisy Hollman : not yet
12:56:35	 From Daisy Hollman : @Anders but it’s not too hard to do manually
12:57:51	 From Daisy Hollman : the thing about 5 nested loops is that you’re going to need to tell us which level of hierarchy corresponds to a shared scratch domain (TeamThreadRange) and which level corresponds to a vector-like instruction (ThreadVectorRange)
12:58:10	 From Anders Johansson : would it be performance portable to manually convert 1D-indices to 2D/3D in a row/column-major fashion? (i = idx / n, j = idx % n)
12:58:44	 From Daisy Hollman : So they’re not really arbitrary levels of hierarchy, they’re more like fixed points in the conceptual space of execution groupings
12:59:05	 From Daisy Hollman : @Anders for teams yes usually
12:59:32	 From Daisy Hollman : though if we see it becoming a problem and/or if there is enough need it’s a feature that’s not hard to add
13:00:03	 From Anders Johansson : thanks, I'll probably post a more concrete question on the slack eventually
13:05:15	 From Dmitry Mikushin : What is the overhead of 3-level parallelism with respect to the GPU thread register pressure? As long as we need to spend some registers to hold the teamMember argument, as I suppose.
13:10:57	 From Chris Siefer : Is the "everybody gets it"  what makes things different from just having member 0 do something?
13:11:07	 From Chris Siefer : For singe
13:11:10	 From Chris Siefer : *single
13:11:28	 From Peter Bosler : If the outer loop is pfor (not reduce) do you still need to protect the last step (now, just writing the reduction result, rather than adding it)
13:12:43	 From Dmitry Mikushin : @Anders Johansson, integer division and remainder are extremely expensive on GPUs, so 1D -> 2D conversion should really not be coded like that.
13:13:06	 From Daisy Hollman : @Dmitry pretty low. much of the team member argument can be constant propagated and doesn’t use as many registers as you think
13:13:58	 From Daisy Hollman : @chris no, for single just having member zero do it is pretty similar. We are allowed to do certain special things like have the first thread that gets there do it instead, but currently I don’t think we do
13:14:11	 From Daisy Hollman : @Peter I’m not sure what you’re asking
13:14:23	 From Anders Johansson : @Dmitry Mikushin that's good to know, the current version of my code just does an MDRangePolicy and lets Kokkos take care of things
13:14:59	 From Peter Bosler : I’ll try on slack
13:15:24	 From Daisy Hollman : the reason you’re protecting the last step is so that all of the threads don’t do it redundantly. Any time that a redundant thing would happen on each thread and lead to the wrong result is when you need single
13:15:47	 From Daisy Hollman : remember that nested parallelism isn’t fork/join. It’s easy to forget that (at least for me; I constantly make that mistake)
13:19:04	 From Peter Bosler : right… I think based on today’s lesson that I should protect it with single, but I”m getting the right answer now on both Cuda & openmp without that protection — I think it’s because each thread is redundantly writing the same thing, so I get away with it
13:19:59	 From Daisy Hollman : yeah, redundant writes to the same thing is typically fine and often faster than using a Single because you avoid a branch instruction and the hardware can often eliminate redundant writes if they’re coalesced
13:20:20	 From Daisy Hollman : but as always, if you care, benchmark
13:20:25	 From Daisy Hollman : and don’t take my word for it
13:20:39	 From Peter Bosler : right. Thanks!
13:30:01	 From Anders Johansson : Can ScratchPadView be multi-dimensional?
13:30:29	 From Daisy Hollman : it’s just memory
13:30:40	 From Anders Johansson : nice, thanks!
13:32:28	 From Tim Williams : "There's an exercise for that." :)
13:33:41	 From Glenn Brook : How is the HBM on the KNL configured for these examples?  Is the KNL just in cache mode?
13:34:19	 From Christian Trott : flat
13:35:00	 From Glenn Brook : Is it being used manually for the scratch pads?
13:35:51	 From Daisy Hollman : is HBM being used?
13:36:12	 From Daisy Hollman : we do have an HBM memory space, but we’re not using it for scratch pads by default
13:37:30	 From Glenn Brook : So, if the KNL is flat HBM mode and it is not being used for the scratch pads, then the KNL results for the scratch stuff is really only leveraging the L1/L2 in the cores, right?
13:37:57	 From Daisy Hollman : It depends
13:38:16	 From Daisy Hollman : we have several options for KNL
13:38:59	 From Glenn Brook : Ok...which options are in use for the results in the graph?
13:40:18	 From Daisy Hollman : @Glenn let’s follow up on this on the Slack afterwards. KNL is one part of Kokkos, but these details aren’t super set in stone
13:40:38	 From Daisy Hollman : our approach, as with everything, is to basically do what’s fastest for our users
13:40:51	 From Glenn Brook : ok, thanks!
13:41:13	 From Daisy Hollman : all of these things you’re asking about have no effect on the frontend semantics, which are the only things we actually guarantee. Anything else can change at any time if it makes people’s code faster
13:48:38	 From Dmitry Mikushin : Could CUDA 9 Cooperative groups be of a use as a resources locking backend?
13:50:16	 From Daisy Hollman : we’ve looked at cooperative groups, but no, that’s not the problem
13:50:47	 From Daisy Hollman : cooperative groups don’t help with the locking problem, though the deadlock issue isn’t a problem on pretty much any GPU that supports cooperative groups anyway
13:50:52	 From Chris Siefer : They're also dog slow
13:51:29	 From Dmitry Mikushin : interesting! I did not check the perf actually, thanks!
13:52:01	 From Glenn Brook : thanks!
13:52:06	 From Evan Harvey : Thank you!
13:52:10	 From Ying Wai Li : Thanks!
13:52:11	 From Alexander Olivas : Thanks!
13:52:12	 From Michele mesiti : Thank you!
13:52:14	 From Joshua Nelson : Thank you!
13:52:18	 From Martin Pokorny : Thank you!
13:52:18	 From Tim Williams : 👏
