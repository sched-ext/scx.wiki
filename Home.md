[sched_ext](https://github.com/sched-ext/scx) is a Linux kernel feature that implements kernel thread schedulers in BPF and dynamically loads them. This wiki contains helpful information on this technology and schedulers implemented with it. Feel free to come to the `#docs` channel in [slack](https://join.slack.com/t/schedextworkspace/shared_invite/zt-24c4on3sk-sHlozdLfCZBODfwU6t6dbw) to share your own.

Be aware that sched-ext is a rapidly evolving ecosystem, so the resources listed here might be slightly outdated.

The ground truth is in the [code](https://github.com/torvalds/linux/blob/master/kernel/sched/ext.c) and the [kernel.org documentation](https://www.kernel.org/doc/html/next/scheduler/sched-ext.html).

Blogs
-----

- [Andrea Righi's blog](https://arighi.blogspot.com/) is full of interesting texts on sched-ext, including
  - [Getting started with sched-ext development](https://arighi.blogspot.com/2024/04/getting-started-with-sched-ext.html) (2024) that covers the basic dev setup for scx development
  - [Writing a scheduler for Linux in Rust that runs in user-space](https://arighi.blogspot.com/2024/02/writing-scheduler-for-linux-in-rust.html) (2024) and [part 2](https://arighi.blogspot.com/2024/03/writing-scheduler-for-linux-in-rust.html) (2024)

- [Changwoo Min](https://blogs.igalia.com/changwoo)'s two-part intro into sched-ext, schedulers, and how to write them in C
  - [sched_ext: a BPF-extensible scheduler class (Part 1)](https://blogs.igalia.com/changwoo/sched-ext-a-bpf-extensible-scheduler-class-part-1/) (2023)
  - [sched_ext: scheduler architecture and interfaces (Part 2)](https://blogs.igalia.com/changwoo/sched-ext-scheduler-architecture-and-interfaces-part-2/) (2024)

- [Jonathan Corbet's short introduction](https://lwn.net/Articles/922405/) and [What's scheduled for sched_ext](https://lwn.net/Articles/974387/) by Daroc Alden, both at LWN
- [Johannes Bechberger](https://mostlynerdless.de)'s blog post [Hello eBPF: Writing a Linux scheduler in Java with eBPF (15)](https://mostlynerdless.de/blog/2024/09/10/hello-ebpf-writing-a-linux-scheduler-in-java-with-ebpf-15/)

Talk Recordings
---------------

There are a few talk recordings (and one podcast episode) on sched-ext. You can find them all in the [Sched-Ext YouTube playlist](https://www.youtube.com/playlist?list=PLLLT4NxU7U1TnhgFH6k57iKjRu6CXJ3yB). The following is a selection of the most notable videos:

### David Vernet

David Vernet gives a lot of talks on sched-ext, this is a collection:

- [Scheduling with superpowers: Using sched_ext to get big perf gains](https://www.youtube.com/watch?v=Cy7-oqdcUCs) (2024) at Kernel Recipes 2024
- [sched ext - David Vernet](https://www.youtube.com/watch?v=MXejs4KGAro&list=PLLLT4NxU7U1TnhgFH6k57iKjRu6CXJ3yB&index=1) (2023) at LSFMM+BPF Summit 2023
- [sched_ext: pluggable scheduling in the Linux kernel](https://www.youtube.com/watch?v=8kAcnNVSAdI) (2023) at Kernel Recipes 2023
- _Tech Over Tea_ podcast episode [Linux Kernel Scheduler Developer | David Vernet](https://www.youtube.com/watch?v=Ta0imAIz31M&list=PLLLT4NxU7U1TnhgFH6k57iKjRu6CXJ3yB&index=5)

### [LSFMM+BPF Summit 2024](https://events.linuxfoundation.org/archive/2024/lsfmmbpf/) 
The recent _Linux Storage, Filesystem, MM & BPF Summit_ also had two talks on sched-ext, giving an update to the previous talk by David Vernet:

- [More features and use-cases for sched_ext](https://www.youtube.com/watch?v=skCBvHVrVhc&list=PLLLT4NxU7U1TnhgFH6k57iKjRu6CXJ3yB&index=9)
- [BPF struct_ops & sched_ext](https://www.youtube.com/watch?v=k_8URIkb2YQ&list=PLLLT4NxU7U1TnhgFH6k57iKjRu6CXJ3yB&index=8) by Kui-Feng Lee

### [LPC 2024 Livestream](https://youtu.be/FmrRfD51cgc?list=PLLLT4NxU7U1TnhgFH6k57iKjRu6CXJ3yB&t=1938)

The Linux Plumbers Conference 2024 had a micro-conference related to sched-ext, [Sched-Ext: The BPF extensible scheduler class MC](https://lpc.events/event/18/sessions/192/#20240918) which covered major topics of the sched-ext community:

- [The current status and future potential of sched_ext](https://lpc.events/event/18/contributions/1694/) by David Vernet
- [Design a user-space framework to implement sched_ext schedulers](https://lpc.events/event/18/contributions/1712/) by Andrea Righi
- [Using sched_ext to improve frame rates on the SteamDeck](https://lpc.events/event/18/contributions/1713/) by Changwoo Min
- [Optimizing Google Search and beyond with pluggable scheduling](https://lpc.events/event/18/contributions/1687/) by  Barret Rhoden and Josh Don
- [A case for using para-virtualized scheduling information with sched_ext schedulers](https://lpc.events/event/18/contributions/1714/) by Himadri Chhaya-Shailesh
- ["Hey, psst, try this." The underground culture around custom CPU schedulers.](https://lpc.events/event/18/contributions/1772/) by Giovanni Gherdovich et al.
- [Deploying and managing sched_ext schedulers in CachyOS](https://lpc.events/event/18/contributions/1873/) by Peter Jung and Piotr Górski
- [Shipping sched-ext: Linux distributions roundtable](https://lpc.events/event/18/contributions/1693/) by Giovanni Gherdovich

Additionally, there was Andrea Righi's talk [Crafting a Linux kernel scheduler that runs in user-space using Rust](https://lpc.events/event/18/contributions/1723/) in the _LPC Refereed Track_.

The whole sched-ext micro-conference has been summed up quite nicely by Jonathan Corbet in his [LWN article](https://lwn.net/SubscriberLink/991205/deed0c808397b420/).