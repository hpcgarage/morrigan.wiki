As it stands, about half of the time in a simulation of a matrix multiply is spent simulating the cache. This means that the ideal for model swapping with be a 50% speedup. If we actually achieve this, we will still be paying the price for sending messages back and forth between CPUs and caches, as well as between caches and the memory network.

Is this the best we can do? There are some potential avenues for speedup. Let's consider them.

1. Swap out the interface as well. But then we lose the power of the interface. Now the component on the other end needs to have knowledge of the swapping, and will need this information for everything that might attach to it. 

2. Swap out the cpu as well. This may work, but we need to think about how we'll train models.

This is more or less what others have done. Sniper has a coarse model that is used between events that would disrupt the pipeline such as branch misses or I-cache misses. Simpoint fast-forwards between points of interest. 

3. Starting coarse and refining. Currently, we start fine and learn simpler models. From a training standpoing, this makes more sense. Were we to start with a coarse simulation, we would need to detect when a more complex model is needed, and likely go back in time to use it. What metric would indicate the coarse model isn't working?