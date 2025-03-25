## Layered Tuning Guide

Layered is a configurable scheduler. It enables defining policies in json which specify how scheduling will be done. There is documentation in code/rustdocs covering what individual parameters (such as protected) do. 

There is not, however, documentation covering common combinations of configuration parameters and the ways in which they interact. This is an attempt at providing that.

### Use Case 1 -- Workload with some latency sensitive threads on heavily loaded NUMA machine.
Lets say the latency sensitive threads are on layer X and the remaining workload threads are on layer Y, with everything else on the host going to layer Z.

#### For Layer X, a good starter configuration might have

* `protected: true` -- protect this layers CPUs from work on other layers.
* `exclusive: true` -- try and reduce latency of tasks on this layers CPUs by keeping SMT siblings free.
* `(not a cfg) overprovision CPUs by ~50%` -- overprovision the number of CPUs given to this layer by 50%, to ensure maximal stickiness.
* `preempt_first: true` -- the interaction of this flag and protected needs to be tested more, but, this has been seen to increase stickiness (i.e. reduce latency due to migrations and subsequent cache misses) when used in configs with properties such as those specified here.
* `cpus_range_pct: set this to something static` -- prevent this layer from needing to (nor being able to) resize dynamically. This effectively trades throughput for keeping caches hotter/keeping these CPUs from ending up allocated to other layers when they may not be doing work.
* `preempt: true` -- this matters less with some of the parameters above, but can't hurt. It enables tasks on this layer to preempt other tasks which may be running on their CPUs.
* `growth_algo: NodeSpreadReverse` -- kernel tasks love CPU 0, so use NodeSpreadReverse to select CPUs starting from the highest numbered ones. Additionally, because in this scenario the machine in question is NUMA, use a NodeSpread growth algo to ensure even representation of NUMA domains in the layer's CPUs.
* `allow_node_aligned: true` -- for NUMA machines, where it is likely affinities are going to be used heavily by applications (i.e. to enforce NUMA locality), respect scheduling policy even for affinitized tasks. Without this, affinitized tasks would be sent to lo fallback DSQs, bypassing scheduling policy.
* `confined` -- use confined layer kind to constrain latency sensitive tasks to those CPUs we're trying to keep them sticky to.

#### For layer Y, a good starter configuration might have
* `allow_node_aligned: true` for the same reasons above.
* `growth_algo: NodeSpread` -- use this growth algo to maximize distance between these threads (which presumably will be a bit thrashy, for cache if nothing else) and latency sensitive threads. also start iteration from core 0 because this layer's tasks are less latency sensitive.
* `confined or grouped` -- set this layer to confined or grouped to enable constraining the resources it is given in terms of cpus.
* `cpus_frac_pct` -- set this to specify the range of CPUs this layer is permitted to use.

#### For layer Z, a good starter configuration might have
* `grouped or confined` -- Maybe use one of these two if dynamically allocating CPUs to layers X or Y to avoid this layer having excess resources which could be being used by other layers. If this is open, make sure to allocate sufficient CPUs to X and Y.
* `allow_node_aligned: true` for the same reasons above.
* `growth_algo: NodeSpreadRandom` -- use this growth algo to ensure that both NUMA nodes have CPUs on this layer while ensuring that the cost/burden of running these tasks is spread across the system.