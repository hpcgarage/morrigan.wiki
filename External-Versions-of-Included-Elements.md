When editing the included elements in SST-Elements, you may find it useful to keep the original element alongside your edited version. While making a copy elsewhere on your drive may make sense at first, dependencies among the makefiles make this difficult. The best solution is to copy the elements within the elements folder, rename it, and then register it. This document will guide you on how to do this for memHierarchy.

### Step 1: Copy the element directory
```
cd sst-elements/src/sst/elements
cp -R memHierarchy memHierarchyExt
```