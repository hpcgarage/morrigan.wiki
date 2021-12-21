An important first step in assessing the potential of the Morrígan project is determining the amount of time spent in each model. Do note that this is time spent in the modeling capacity of the component, and not the time spent in interfacing with other components. If we do model swapping as outlined in the original paper, we will only be able to save time on the models and not on any of the time spent sending messages between components. Thus, we need a way to determine time spent in each component. 

## Timer Resolution
This technique relies on the availability of a high-resolution timer, as it will potentially be switched on and off very quickly. The code in [this repo](https://github.com/plavin/timer-test) will help you determine the resolution of the clock on your system.

## Kingsley

In Kingsley, the following methods are considered modeling functions:
```
noc_mesh::clock_handler
noc_mesh::handle_input_r2r
noc_mesh::handle_input_ep2r
```

## memHierarchy

In memHierarchy, the following methods are considered modeling functions:
```
Cache::handleEvent
Cache::clockTick
```

### Notes

1. While ```route``` is a modeling function but is a subroutine that will be captured when handling other modeling functions. Additionally, it is called as part of non-modeling functions such as ```init``` and the ```noc_mesh``` constructor.

2. LinkControl is an integral part of Kingsley. I still need to determine if it can be swapped as well.

## Proper Benchmarking

You need to consider the following when comparing timing results:

1. You should make sure that the wall clock times for the simulation with and without the per-component timings enabled are very close. As there is unavoidable variability in Ariel runs, you can't compare a single run with component timings to a run without. You need to get a range of times for both.
2. All other stats should be disabled for a fair evaluation.
