This page will serve as a log of bugs I encounter while working in SST.

## Requests Not Routed Properly

### Symptoms
1. The simulation hangs.
2. No read requests are ever satisfied.
3. Messages aren't routed through Kingsley properly.

### Cause
Every memHierarchy component that has MemLink component for either the cpulink or the memlink subcomponent must have a MemLink on the other subcomponent as well. For instance, you cannot set a Cache's cpulink subcomponent to be a MemLink and then try to use the cache port. You must use a MemLink on its memlink port instead. This applies to DirectoryControllers as well.

## Kingsley groups cannot be both source and destination
If you look at the source code in `sst-elements/src/sst/elements/memHierarchy/memNICBase.h`, in `processInitMemRtrEvent`, you'll see that when processing the initial router events, it won't add a group to both the source list and the dest list for a router.

## Initialization Errors on Ubuntu 20.04, gcc 9.3.0.
See [this issue](https://github.com/sstsimulator/sst-core/issues/766) in the sst-core repo.

## Kingsley requires at least 2 rows and 2 columns in the mesh
Assumptions made in the initialization code of Kingsley force you to have at least 2 rows and 2 columns in the mesh.


