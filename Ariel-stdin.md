The SPEC benchmark suite is a standard set of benchmarks used by academia and industry to evaluate processor designs. As such, we are interested in supporting it for SST. 

If you examine the commands that SPEC executes, you'll see many of the benchmarks expect their input from stdin. (You can find these commands with `specinvoke`, as described in step 12 on [this page](https://www.spec.org/cpu2017/Docs/runcpu-avoidance.html). 

However, Ariel does not support reading from standard input, but it shouldn't be hard to add it. Ariel take the executable as a parameter and forks it to begin its execution. We just need to set up the files before hand, as any student taking their first systems class would do. 

## Work Log

This section is a somewhat stream of consciousness log of my work. 

### Support new args 

How do we add an argument to Ariel? We need to modify the following files:

- `arielcpu.h` - add the `appstdin` param
