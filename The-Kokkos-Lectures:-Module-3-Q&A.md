12:00:44	 From James C Phillips : Anybody else hear a buzzing noise?
12:00:54	 From Sean Isaac Geronimo Anderson : can confirm
12:00:54	 From Ondřej Čertík : Yes, I hear it too.
12:06:19	 From Andrew MacFadyen : “Meeting being recorded” window is blocking slides
12:06:28	 From alexandru.savulescu@epfl.ch : Hey. One silly question, how did you come up with the name ‘Kokkos’ ?
12:07:00	 From Andrew MacFadyen : ok gone now
12:07:00	 From Damien Lebrun-Grandie : From Greek “seed”
12:07:16	 From SHAHZEB SIDDIQUI : Can you please upload the slides in https://github.com/kokkos/kokkos-tutorials/tree/main/LectureSeries
12:07:51	 From Daniel Arndt : also for fine-grain data parallelism
12:09:13	 From Damien Lebrun-Grandie : We were going to upload after the talk
12:09:56	 From Damien Lebrun-Grandie : If needed I can push elsewhere the last copy I have
12:10:35	 From Damien Lebrun-Grandie : (Christian did a last minute change and we want to avoid blowing up the size of the repo)
12:17:53	 From vinayr : In exercise 03, is the variable ‘result’ automatically copied from device to host? I see we are not doing a deep copy and UVM is disabled.
12:18:45	 From Damien Lebrun-Grandie : Yes
12:25:37	 From Andrew Till : There’s a ‘hide sidebar’ when you’re not in full-screen
12:25:40	 From Suyash Tandon : Click on hide side bar maybe?
12:31:51	 From David Roos Launchbury : what's the suggestion if you do have ragged structure? 
12:32:19	 From Daisy Hollman : Use Schedule<Dynamic>
12:32:26	 From Daisy Hollman : but also it’s complicated
12:32:39	 From Daisy Hollman : ragged structure is hard on GPUs in general
12:32:52	 From Daisy Hollman : but MDRangePolicy is probably not what you want for ragged structure
12:33:24	 From Daisy Hollman : We have other nested parallelism patterns that we’ll talk about at some point that might suit you better
12:33:47	 From David Roos Launchbury : ok, thanks!
12:35:11	 From JaeHyuk Kwack : For tiling size, what do you mean “fail”? Failing in getting an optimal performance, or getting a runtime error?
12:35:27	 From Daniel Arndt : Failing at run time.
12:35:38	 From JaeHyuk Kwack : Got it. Thanks.
12:42:14	 From David Roos Launchbury : do these parallel_for with work tags still need a fence() in between or are they guaranteed to be called one after the other?  
12:42:34	 From David Roos Launchbury : (assuming you want them to)
12:42:51	 From Daniel Arndt : work tags don't change anything about synchronization.
12:43:00	 From David Roos Launchbury : ok
12:43:05	 From Daisy Hollman : all parallel_fors are guaranteed to be called in order
12:43:11	 From Daisy Hollman : even if they have different tags
12:43:22	 From Daisy Hollman : *as long as they’re on the same execution space
12:44:07	 From David Roos Launchbury : ok thx!
12:48:03	 From Hang Song : Are “Kokkos::ALL” and “Kokkos::ALL()” the same thing?
12:48:19	 From Daisy Hollman : yes
12:49:01	 From David Roos Launchbury : it was mentioned earlier that a view can be used as a reduction argument. is there an example for that somewhere? 
12:50:54	 From Ed D'Azevedo : is there a stride argument in view, say access only even entries?
12:53:17	 From Daisy Hollman : no. we don’t have strided slicing
12:54:50	 From Daniel Arndt : @David Nothing I have at hand right now. You should be able to just use a View as reduction argument.
12:55:46	 From David Roos Launchbury : ok, i'll just have a go
12:58:37	 From Kyle Thompson : For libraries that rely heavily on explicit template instantiation, what you do recommend doing about the type of Kokkos::sub view?
12:58:46	 From Daisy Hollman : @David the talks will be on YouTube
12:59:53	 From Daisy Hollman : @Kyle you can use LayoutStride, or you can do a `using` somewhere that has the `decltype` of the relevant subview
12:59:54	 From Daniel Arndt : @Kyle Can you specify your question? What are you concerned about?
13:00:27	 From Daisy Hollman : But also if you have ETI you can still have deduced types
13:01:11	 From Daisy Hollman : you just put them in the templates before you instantiate them, and trigger the type deduction when you explicitly instantiate the templates, just like any other deduced type
13:03:06	 From Kyle Thompson : @Daniel I think @Daisy answer my questions.  I’m currently relying on decltype(...subview) to deduce the type of the subview passed around and switch execution spaces.   I haven’t tried LayoutStride, but that sounds like a good idea if I know about the original view.
13:08:47	 From Daisy Hollman : @Kyle be careful, though; LayoutStride will be less efficient in many cases than the actual deduced type of the subview
13:10:20	 From Hang Song : If I create two host mirror views of a view which is allocated on CudaSpace, do the two host mirror views point to the same memory address on the HostSpace, or they are able to store different data?
13:11:16	 From David Roos Launchbury : silly question: is there an equivalent to push_back for views? (in runtime dimensions, obv,)
13:11:29	 From Daisy Hollman : @David no
13:11:37	 From Daisy Hollman : for various reasons, this is hard to do
13:11:50	 From Daisy Hollman : allocation on a GPU is very hard
13:12:26	 From Kyle Thompson : @Daisy, Thanks that’s good info
13:13:05	 From David Roos Launchbury : sure. i was just wondering, mainly for filling view in the first place without having to do a detour to std:vector
13:13:17	 From Daisy Hollman : @Hang no they’re different if they’re created from the CudaSpace view. If you create the second one from the first host mirror view, they’ll point to the same data
13:13:18	 From David Roos Launchbury : (before going to gpu)
13:14:15	 From Hang Song : @Daisy: Thanks for the reply!
13:14:49	 From Daisy Hollman : @David if there is really no way to figure out the size in advance, there are things you can do, but we find that most of the time it’s just because people are used to using push_back with vector
13:15:32	 From David Roos Launchbury : there's definitely no way, think mesh generation for arbitrary geometries
13:16:45	 From Daniel Arndt : But at some point you really know the size you need and you can always call realloc to set the appropriate size for a View (and deep copy to the device then).
13:17:57	 From David Roos Launchbury : ah, i hadn't thought of that
13:18:09	 From David Roos Launchbury : will have a look, thx
13:19:37	 From Daisy Hollman : @David yeah, what Daniel said. That’s what I meant by “know the size in advance”. If it’s too expensive to do some sort of multipass approach (in the worst case), it’s not something you’re likely to be doing on the host anyway because it’s a hotspot in your code that you want to make faster
13:21:20	 From David Roos Launchbury : hehe, this part is actually the performance-irrelevant part, so i could easily do a two-pass 
13:24:55	 From Daisy Hollman : @David we do have applications that definitely need parallel push_back-like patterns no matter how you look at it, and it basically comes down to those applications are really hard to write. It’s possible and we have some patterns to handle it, but basically you want to try everything else first
13:26:49	 From David Roos Launchbury : i will, thanks :) 
13:37:11	 From Junchao Zhang : Does kokkos support atomics on doubles, and complex doubles?
13:37:33	 From Daisy Hollman : yes
13:38:03	 From Daisy Hollman : and arbitrary types (with certain restrictions that are probably less strict than you might think)
13:38:03	 From Martin Pokorny : on complex multiply, too?
13:38:06	 From Daisy Hollman : yes
13:38:34	 From Kyle Thompson : Including atomics on Kokkos::Complex<double>?
13:39:14	 From Daisy Hollman : we actually support arbitrary atomic operations. They’re not always cheap, but they’re supported
13:39:18	 From Kyle Thompson : ok good deal.  Thanks
13:40:00	 From Trey White : need_sync_*() returns void?
13:41:05	 From Daniel Arndt : No, we need to fix that in the slide. They return bool
13:42:54	 From Kevin Manktelow : In run_a/run_c - must we call "modify_device()" prior to modification?  Or is it sufficient to just call it before the next "sync_host()" call?
13:43:36	 From Daniel Arndt : The latter.
13:48:57	 From James C Phillips : Could the DualView interface be reduced to a single call that both syncs and returns either a const or non-const view?
13:48:59	 From JaeHyuk Kwack : Thanks!
13:49:01	 From Sean Isaac Geronimo Anderson : thanks very much and have a great weekend!
13:49:05	 From David Roos Launchbury : thank you!
13:49:07	 From Martin Pokorny : Thanks
13:49:09	 From Joshua Nelson : Thank you!
13:49:10	 From Daisy Hollman : Thanks everyone!
13:49:10	 From Tim Williams : 👏
13:49:11	 From Chris Edsall : Thanks!
13:49:11	 From Glenn Brook : thanks
13:49:15	 From Kyle Thompson : Thanks!
13:49:29	 From Balint Joo : Thanks Christian!
13:50:13	 From Hang Song : Can I apply to join the Slack?
13:50:36	 From Christian Trott : yeah
13:50:40	 From Christian Trott : Whats your email address
13:50:49	 From Hang Song : songhang@stanford.edu
13:51:23	 From Kevin Manktelow : It seems like DualView and UVM memory space can server similar roles, what are the use-cases where each would be most advantageous?
13:51:35	 From Hang Song : I tried to join, but it says it does not have the account on the list.
13:52:09	 From Christian Trott : Ah standford.edu does not allow me to whitelist the domain
13:52:36	 From Christian Trott : I send you an individual invite
13:53:09	 From Christian Trott : @Hang Song you should have an invite in your email
13:53:13	 From Hang Song : I see. Just a follow up, would that be a typo (stanford.edu)
13:53:24	 From Hang Song : Oh, just got it.
13:53:26	 From Hang Song : Thanks!
13:53:41	 From Christian Trott : Regarding UVM vs DualView
13:53:43	 From Ellen Wagman : I’m also interested in Kevin Manktelow’s question
13:55:18	 From Kevin Manktelow : Yes, thanks
13:55:20	 From Ellen Wagman : I see
13:55:31	 From Kevin Manktelow : I can get used to manually declaring the copies for that much of a speed-up!
13:55:55	 From Ellen Wagman : So if we got similar performance with UVM vs dual views, it was due to the amount of work we were trying not being enough syncs
13:57:10	 From Ellen Wagman : Thank you!
13:57:28	 From Kevin Manktelow : Thanks, great lectures - very informative