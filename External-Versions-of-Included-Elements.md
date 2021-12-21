EDIT: None of this works. Just edit the element you want to edit. Compilation times are bad and must be dealt with appropriately.

When editing the included elements in SST-Elements, you may find it useful to keep the original element alongside your edited version. While making a copy elsewhere on your drive may make sense at first, dependencies among the makefiles make this difficult. The best solution is to copy the elements within the elements folder, rename it, and then register it. This document will guide you on how to do this for memHierarchy.

### Step 1: Copy the element directory
```
cd sst-elements/src/sst/elements
cp -R memHierarchy memHierarchyExt
```

### Step 2: Rename the component
You should put this in a a file and run this from the `elements` directory (not the `memHierarchyExt` directory) as the file will edit itself otherwise. At this time I am unsure if this is necessary or not.

```bash
# Exit if any command (importantly cd) fails
set -e

# Move to memHierarchyExt directory. If this file is in the same directory it will modify itself.
cd memHierarchyExt

if [ -f ".RENAMED" ]; then
    echo "Files have already been renamed. Aborting."
    exit 1
fi

# Remove .lo files
make clean

# Change all references of library name to new name
grep -rl '"memHierarchy"' * | xargs -i@ sed -i 's/"memHierarchy"/"memHierarchyExt"/g' @

# Create a file to mark that we have already renamed the files here
touch .RENAMED
```

### Step 3: Compile normally and rename libraries
```
cd memHierarchyExt
make
mv libmemHierarchy.la libmemHierarchyExt.la
mv .libs/libmemHierarchy.la .libs/libmemHierarchyExt.la
mv .libs/libmemHierarchy.so .libs/libmemHierarchyExt.so
```

### Step 4: Register the component
```
sst-register memHierarchyExt memHierarchyExt_LIBDIR=$PWD/.libs
sst-register SST_ELEMENT_SOURCE memHierarchyExt=$PWD
```

### Step 5: Check that registration was successful
The following command should produce equivalent output to the original component (save the name).
```
sst-info memHierarchyExt
```